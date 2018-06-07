## Application Level
## Infrastructure Level
Current Architecture: Syslog -> Rsyslog -> Logstash -> Elastic Search
1. **Syslog -> Rsyslog**:
      1. **imuxsock** (Currently used): This module provides the ability to accept syslog messages from applications running on the local system via Unix sockets. Loaded by adding the following line, `module(load="imuxsock")`.
      2. **imfile**: This module provides the ability to convert any standard text file into a syslog message. Loaded by adding `module(load="imfile" PollingInterval="1")` where the **PollingInterval** is interval after which this file is **tailed** for changes . Now as mentioned above imfile converts the text file to syslog message so we can mention the severity of this syslog message via : 
   ```input(type="imfile"
      File="/var/log/ngnix1.log"
      Tag="nginx"        # tag of the syslog message
      Severity="error"   # severity of the syslog message to be generated
      Facility="local7") # facility of the syslog message to be generated 
   ```
      3. **imtcp**: This module provides the ability to receive syslog messages via TCP .We can also specify port number and maximum number of connections in this module.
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
           4. **Writing to Elastic Search**: We write the entries to the elasticsearch via **omelasticsearch** module of  the ryslog which is compatible with ubuntu 14.04 (our current servers) . We can even specify bulkindex mode  in the omelasticsearch module also we can have dynamic index names as ones which have at present like **mailtech-logstash-{YYYY.MM.DD}** where the suffix is current date in this format. For ex : 
 ```
        template(name="elasticidx-laravel" type="string" string="mailtech-logstash-%timestamp:::date- 
        year%.%timestamp:::date-month%.%timestamp:::date-day%")
 ```
now just do this in your action of omelasticsearch module `searchIndex="elasticidx-laravel" dynSearchIndex="on" ` and we can do this similarly for the dynamic search type . Also we can specify the queue(where these entries are stored before being added to the ES) `type, size, dequeuebatchsize` and also we can specify `resumeretrycount` i.e number of times to if Elasticsearch is unreachable if it's set to -1 it  means to try indefinitely if the ES is down . For example : 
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