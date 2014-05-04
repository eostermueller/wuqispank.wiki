Here are instructions for building and launching wuqiSpank.
You may perform Step 3 before Step 2 -- works either way.

## Prerequisites
* 1.7 JDK (required to get ConcurrentLinkedDeque)
* [Maven](http://maven.apache.org/guides/getting-started/maven-in-five-minutes.html)
* Eclipse
* [Eclipse M2E Plugin](http://www.himainc.com/files/m2e.pdf)

## Step 1 - Local Repo
Eventually, I'll try to get these into a Maven central repository, but for now you need to manually add these three jar files to your local Maven repository:
* ```mvn install:install-file -Dfile=mxgraph-core.jar -DgroupId=com.jgraph -DartifactId=mxgraph-core -Dversion=2.4.0.4 -Dpackaging=jar```
* ```mvn install:install-file -Dfile=intrace-agent.jar -DgroupId=org.intrace -DartifactId=agent -Dversion=31 -Dpackaging=jar```
* ```mvn install:install-file -Dfile=headlessInTraceClient-1.0.jar -DgroupId=org.intrace -DartifactId=headlessInTraceClient -Dversion=1.0 -Dpackaging=jar```

## Step 2 
* Open a browser to ```https://github.com/eostermueller/wuqispank``` and "Download ZIP" (bottom right of page).
* Unzip the file to new folder that we'll refer to as WUQISPANK_HOME
* cd to ```WUQISPANK_HOME/wuqispank-master/wuqiSpank```
* ```mvn test``` should get you this output:

```
Results :

Tests run: 70, Failures: 0, Errors: 0, Skipped: 1

[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 7.194 s
[INFO] Finished at: 2014-05-04T09:06:42-06:00
[INFO] Final Memory: 11M/226M
[INFO] ------------------------------------------------------------------------
```
* ```mvn package``` should get you this output:
`[INFO] `
`[INFO] --- tomcat7-maven-plugin:2.0:exec-war-only (tomcat-run) @ wuqiSpank-war ---`
`[INFO] ------------------------------------------------------------------------`
`[INFO] BUILD SUCCESS`
`[INFO] ------------------------------------------------------------------------`
`[INFO] Total time: 11.072 s`
`[INFO] Finished at: 2014-05-04T09:08:57-06:00`
`[INFO] Final Memory: 26M/365M`
`[INFO] ------------------------------------------------------------------------`
* Start the wuqiSpank web application:```java -jar target/wuqiSpank.jar```
`********************************************************************`
`*** WARNING: Wicket is running in DEVELOPMENT mode.              ***`
`***                               ^^^^^^^^^^^                    ***`
`*** Do NOT deploy to your live server(s) without changing this.  ***`
`*** See Application#getConfigurationType() for more information. ***`
`********************************************************************`
`May 04, 2014 9:09:51 AM org.apache.coyote.AbstractProtocol start`
`INFO: Starting ProtocolHandler ["http-bio-8080"]`
* Open a browser to ```http://localhost:8080/wuqiSpank```

## Step 3 - Eclipse
Open Eclipse.
Choose File / Import / Existing Maven Project
Point to WUQISPANK_HOME/wuqispank-master
 