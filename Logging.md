## Application Level

## Infrastructure Level 

Current Architecture: Syslog -> Rsyslog -> Logstash -> Elastic Search 

1. **Syslog -> Rsyslog**: 
      1. **imuxsock** (Currently used): This module provides the ability to accept syslog messages from applications running on the local system via Unix sockets. Loaded by adding the following line, `module(load="imuxsock")`. 
      2. **imfile**: This module provides the ability to convert any standard text file into a syslog message. Loaded by adding `module(load="imfile")`.
      3. **imtcp**: 
      4. **imudp**: 

2. **Rsyslog -> Elastic Search**: 