# Install and Run
NOTE:  All steps must be performed on the machine ("myserver.com" is used in this example) running the Java JDBC web app that you want to trace.

1. Download [intrace-agent.jar](http://intracesite.appspot.com/files/intrace-agent.jar).

2. Using path of the file downloaded above, add the following JVM parameter to the Java JDBC web app to be traced:  
    ```
    -javaagent:c:\mypath\intrace-agent.jar=[gzip-true[exit-stack-trace-true
    ```
3. Download [wuqiSpank-0.01.jar](https://github.com/eostermueller/wuqispank/releases/download/Beta_0.01/wuqiSpank-0.01.jar).

4. Launch wuqiSpank web app by running "java -jar wuqiSpank-0.01.jar"

5. Exercise your JDBC web application, so wuqiSpank has some SQL to review.

6. View wuqiSpank Table Access Timelines by pointing browser to http://myserver.com:8080/wuqiSpank

# Configure <a id="config"></a>
Documentation    | Config Location | Notes
--------|-----------|-----------
a|b|c
```org.headlessintrace.jdbc.OracleProvider```|11g|Default configuration
```org.headlessintrace.jdbc.MySqlProvider```|5.1.31|
```org.headlessintrace.jdbc.HsqldbProvider```|1.8.0.10|
[(doc)](https://github.com/eostermueller/headlessInTraceClient/wiki/Parameters%20for%20intrace-agent.jar) | On the java command line for the SUT -- the JDBC web app you want to trace | 
[(doc)](https://github.com/eostermueller/wuqispank/wiki/Configuration-Reference) | web.xml for the wuqiSpank web app | For example, there are settings here for deciding which JDBC driver wuqiSpank will trace (MySQL, Oracle, DB2, etc...)
[(doc)](http://tomcat.apache.org/maven-plugin-2.0/tomcat7-maven-plugin/run-mojo.html) | Command line for starting the wuqiSpank web app| Example:  Add "-Dmaven.http.port=3333" to "java -jar wuqiSpank.jar" command to change the HTTP port wuqiSpank listens on.
```org.headlessintrace.jdbc.PostgresProvider```|9.2|

Configuration happens in a few different places.
Documentation | Config Location | Notes
--------|-----------|-----------
a | b | c


```
.extract/webapps/wuqiSpank/WEB-INF/web.xml
```

The ```.extract``` folder is created as a child folder when you launch ```java -jar wuqiSpank.jar``` and Tomcat unzips itself onto the file system ([documentation](https://tomcat.apache.org/maven-plugin-2.0/executable-war-jar.html) ).
The folder structure looks like this:
```
.extract/
├── conf
├── logs
├── webapps
│   ├── wuqiSpank
│   │   ├── WEB-INF
│   │   │   ├── classes
│   │   │   └── lib
└── work
```