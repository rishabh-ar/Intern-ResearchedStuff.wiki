## Application Level
### MTLog Facade
1. Implements `PSR Logger Interface` provides all the functionality that Monolog's Log facade performs .
2. This generates syslog message via `syslog()` function in php . 
3. We just use `stringify()` function in LineFormatter for stringifying the message and the context array we injected the processors in the MTLogger constructor it prepends the results to final message format so in future if you need to add the
values that should be prepended in the syslog message we have to modify the rsyslogd.conf file and add a rule for it also add it to the elasticsearch template as a field see below.
### MTLog v/s Monolog
| No. Of Logs | MTLog   | Monolog|
|-------------|----------|--------------|
|10000|0.421 sec| 1.005 sec|
|50000|2.345 sec|5.338 sec|
|100000|4.781 sec|10.829 sec|

### Why MTLog is faster than Monolog\Log? 
Since we specify no formatter by ourselves, Monolog uses it's default formatter, the LineFormatter. 
```
$record = array('message' => (string) $message,
            'context' => $context,
            'level' => $level,
            'level_name' => $levelName,
            'channel' => $this->name,
            'datetime' => $ts,
            'extra' => array()) 
```
Function calls: `AbstractProcessing Handler::handle()` -> `LineFormatter::format($record)` -> `NormalizerFormatter::format($record)` -> `NormalizerFormatter::normalize($record)` (recursive function)                                        

The `format` function of `NormalizerFormatter` is a recursive function that tries to parse the objects of the class which don't have `__toString()` function defined. For E.g.- handling an n-dimensional array and writing it into a pretty format in the syslog. This recursive function overheads adds to the time. 

In the constructor of LineFormatter we specify the pattern in which want our messages to be in our case `%channel%.%level_name%: %message% %context% %extra%` now it also uses str_replace function for replacing the variable names with their value which is a costly `message_length * num_recordfields` overhead. Now since these things are not present in MTLog, it makes it faster. If we remove these functions from the Lineformatter Monolog's Log will perform as fast as our MTLog.

### Solution to our Problem
Write another Formatter in Monolog which is very similar to the LineFormatter but instead of format function it uses stringify directly to convert the message and context to the string (omitting the pretty printing part) and then add it to the list of formatters. 

## Infrastructure Level
Current Architecture: Syslog -> Rsyslog -> Logstash -> Elastic Search
1. **Syslog -> Rsyslog**:
      1. **imuxsock** (Currently used): This module provides the ability to accept syslog messages from applications running on the local system via Unix sockets. Loaded by adding the following line, `module(load="imuxsock")`.
      2. **imfile**: This module provides the ability to convert any standard text file into a syslog message. Loaded by adding `module(load="imfile" PollingInterval="1")` where the **PollingInterval** is interval after which this file is **tailed** for changes . 

         Usage:- 
         ```
           input(type="imfile"
               File="/var/log/ngnix1.log"
               Tag="nginx"        # tag of the syslog message
               Severity="error"   # severity of the syslog message to be generated
               Facility="local7") # facility of the syslog message to be generated 
         ```
      3. **imtcp**: This module provides the ability to receive syslog messages via TCP. We can also specify port number and maximum number of connections in this module.
      4. **imudp**: This module provides the ability to receive syslog message via UDP.

2. **Rsyslog -> Elastic Search**: 
      1. **via Logstash** (Current Architecture): Send data to Logstash, which parses it using grok patterns and then write in ES. 
      2. **vis Rsyslog directly**: 
           1. **Rsyslog Properties**: Data items in rsyslog.  The most important ones are those that stem from received messages. E.g.- msg, hostname, fromhost.  
           2. **Parsing the message**: Rsyslog provides us with custom parsing tools like mmnormalize. We define a rulebase. Internally Rsyslog creates a parse-tree (faster than regex matching) to set the variables in the rulebase.  

                Sample Rulebase for Nginx Logs:- 
                ``` 
                 action(type="mmnormalize" rule=["rule=:%request_id:word% %request_time:float% %clientip:word% %ident:word% %auth:word% \"%verb:word% %request:word% HTTP/%httpversion:float%\" %response:number% %bytes:number% \"%referrer:char-to:\"%\" %agent:rest%"]) 
                ```
                You can access these variables via `$!variable_name`, E.g.- `$!request_id`   
           3. **Templates**: 
                1. **Json Template**: Helps to convert the syslog message into a JSON which can be written into elastic search. We can set custom keys and use the Rsyslog properties or the variables from the defined rulebase as the value to define key-value pairs of the required JSON.   

                   Sample JSON template for Laravel Logs: 
                   ``` 
                    template(name="LaravelTemplate"
                            type="list"
                            option.json="on") {
                              constant(value="{")
                              constant(value="\"severity\":\"")       property(name="syslogseverity-text")
                              constant(value="\",\"hostname\":\"")    property(name="hostname")
                              constant(value="\",\"timestamp\":\"")   property(name="timereported" dateFormat="rfc3339")
                              constant(value="\",\"host\":\"")        property(name="fromhost-ip")
                              constant(value="\",\"program\":\"")     property(name="programname")
                              constant(value="\",\"type\":\"")        property(name="syslogfacility-text")
                              constant(value="\",\"message\":\"")     property(name="msg")
                              constant(value="\"}")
                   }
                   ```
                2. **Index Template**: Used to specify the index in Elastic Search on which the Log message will be written. Index can be dynamic and can be specified via a template. 

                    Sample Index template: 
                    ```
                     template(name="elasticidx-laravel" type="string" string="mailtechapi-%timestamp:::date-year%.%timestamp:::date-month%.%timestamp:::date-day%")
                    ```
                    Above template specified that data will be written on the index `mailtechapi-date`. A new index will be created everyday.    
           4. **Writing to Elastic Search**: We write the entries to the elasticsearch via **omelasticsearch** module of  the ryslog which is compatible with ubuntu 14.04 (our current servers) . We can even specify bulkindex mode  in the omelasticsearch module also we can have dynamic index names as shown above. 
               
                 Now just do this in your action of omelasticsearch module `searchIndex="elasticidx-laravel" dynSearchIndex="on" ` and we can do this similarly for the dynamic search type . Also we can specify the queue(where these entries are stored before being added to the ES) `type, size, dequeuebatchsize` and also we can specify `resumeretrycount` i.e number of times to if Elasticsearch is unreachable if it's set to -1 it  means to try indefinitely if the ES is down . You can specify multiple ES servers, by making an array of servers instead of a single value and Rsyslog will itself load balance in between the servers in round robin fashion. 

                For example : 
                ``` 
                action(type="omelasticsearch"
                      server="localhost:9200"
                      serverport="9200"
                      template="LaravelTemplate"
                      searchIndex="elasticidx-laravel"
                      dynSearchIndex="on"
                      searchType="test-type"
                      bulkmode="on"
                      maxbytes="100m"
                      queue.type="linkedlist"
                      queue.size="5000"
                      queue.dequeuebatchsize="300"
                      action.resumeretrycount="-1")
                ```  
3. **Monitoring Rsyslog Internal Stats**: 
     1. **impstats**: This module provides periodic output of rsyslog internal counters.

          Sample Config
          ```
            module(
              load="impstats"
              interval="3"              # Time interval to generate stats (in seconds)
              resetCounters="on"        # to get deltas (e.g. # of messages submitted in the last 10 seconds)
              log.file="/tmp/stats"     # file to write those stats to
              log.syslog="off"          # don't send stats through the normal processing pipeline. 
            )

          ```
         You can analyze the logs using the Impstats Analyzer Online. Refer to [9]. 

4. **Rsyslog queues**: Currently, queues are used for the main message queue and for the actions. There are many queue modes. The most useful mode is the disk-assisted queue mode. It provides the features of both in-memory queues and the disk queues by defining 2 values, `highWatermark` and `lowWatermark`. If the queue size reaches high watermark elements, the queue begins to write data elements to disk. It does so until it reaches the low water mark elements. At this point, it stops writing until either high water mark is reached again or the on-disk queue becomes empty, in which case the queue reverts back to in-memory mode, only. While holding at the low watermark, new elements are actually enqueued in memory.
       
      Sample config for the main_queue
      ```
      main_queue(
  	 queue.workerThreads="1"
  	 queue.dequeuebatchSize="3000"
  	 queue.type="linkedlist"
  	 queue.spoolDirectory="/home/virus_/rsyslog_files"
  	 queue.fileName="bachekuchlogsinmsgqueue"
  	 queue.size="100000"
  	 queue.saveOnShutdown="on"
	 queue.highWatermark="50000"
	 queue.lowWatermark="30000"
      )
      ```

## Configuring Nginix logs (Without using Rsyslog) :
We can store the data in the ngnix access.log in Json format currently we have this format of storing ngnix log ` log_format main '$request_id $request_time $remote_addr - $remote_user '
                '"$request" $status $body_bytes_sent '
                '"$http_referer" "$http_user_agent"' ` we can store this in json format in ngnix's log .Then we will not 
need to specify the rulebase in our rsyslogd.conf file atleast for Ngnix

## Test Results for using Architecture level changes

Some test results for Laravel Logs. 

| No. Of Logs Sent |  Queue used  | Max Queue Size | Batch Size| Time Taken|
|-------------|----------|--------------|-------|------|
|30000|linkedlist| 500|50|5m 26s|
|50000|linkedlist| 60000|2000|19s|
|100000|linkedlist| 60000|2000|31s|
|200000|linkedlist| 60000|2000|1m 15s|
|1000000|linkedlist| 60000|2000|4m 41s|
|1000000|Disk-assisted| 60000|2000|160000 logs in 35m||

In the last test, lowWatermark was 20000 elements and highWatermark was 50000 elements. As soon as the no. of elements in the queue crosses the highWatermark it starts writing the queue in disk thereby contributing to the overhead time. 

### References
1. [MTLog Code](https://github.com/media-net/mailtech-api/tree/feature/customLogger)
2. [Monolog](https://github.com/Seldaek/monolog)
3. [Rsyslog Propoerties](https://www.rsyslog.com/doc/master/configuration/properties.html)
4. [mmnormalize](https://www.rsyslog.com/doc/mmnormalize.html)
5. [Templates](https://www.rsyslog.com/doc/v8-stable/configuration/templates.html)
6. [omelasticsearch](https://www.rsyslog.com/doc/v8-stable/configuration/modules/omelasticsearch.html)
7. [Rsyslog queues](https://www.rsyslog.com/doc/v5-stable/concepts/queues.html) 
8. [impstats](https://www.rsyslog.com/doc/v8-stable/configuration/modules/impstats.html)
9. [Online Impstats Analyzer](https://www.rsyslog.com/impstats-analyzer/)