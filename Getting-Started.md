# Install and Run
Except where noted, all steps below must be performed on the machine running the Java JDBC web app that you want to trace.  "myserver.com" is used in this example.

1. Download [intrace-agent.jar](http://intracesite.appspot.com/files/intrace-agent.jar).

2. Using path of the file downloaded above, add the following JVM parameter to the Java JDBC web app to be traced:  
    ```
    -javaagent:c:\mypath\intrace-agent.jar=[gzip-true[exit-stack-trace-true
    ```
3. Download [wuqiSpank-0.02.jar](https://github.com/eostermueller/wuqispank/releases/download/Beta_0.02/wuqiSpank-0.02.jar).

4. If your app is not using Oracle 11g, [configure wuqiSpank](Configuration-Reference) with the JDBC driver you are using. 

5. _**THIS REQUIRES JAVA 1.7**_.  Launch wuqiSpank web app by running `java -jar wuqiSpank-0.02.jar`.

6. Exercise your JDBC web application, so wuqiSpank has some SQL to review.

7. On any machine you want, view wuqiSpank Table Access Timelines by pointing browser to http://myserver.com:8080/wuqiSpank

# Configure <a id="config"></a>

Advanced users might need [these things](Advanced Configuration).
All configuration happens in the following three places:

Documentation    | Program | Config Location | Notes
--------|-----------|-----------|-----------
[(doc)](https://github.com/eostermueller/headlessInTraceClient/wiki/Parameters%20for%20intrace-agent.jar) | JDBC web app you want to trace | java command line | From step 2, above. Use the entire `-javaagent` parm from above section.
[(doc)](https://github.com/eostermueller/wuqispank/wiki/Configuration-Reference) | wuqiSpank web app | web.xml | Tells wuqiSpank which JDBC driver to trace.
 | wuqiSpank web app | `java -jar` command line | From step 5, above.  By default, wuqiSpank web app receives browser requests on port 8080.  Add "-httpPort=8079" to change port.