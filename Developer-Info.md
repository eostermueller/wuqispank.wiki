Here are instructions for building and launching wuqiSpank.

## Prerequisites
* 1.7 JDK (required to get ConcurrentLinkedDeque)
* [Maven](http://maven.apache.org/guides/getting-started/maven-in-five-minutes.html)
* Eclipse
* [Eclipse M2E Plugin](http://www.himainc.com/files/m2e.pdf)
* A JDBC application (normally a web application like [Java PetStore](http://www.oracle.com/technetwork/java/index-136650.html)) that you want to trace.

## Overview
These instructions will help you start the wuqiSpank webapp, so you can see graphical traces of your webapp's JDBC SQL.

Currently, your JDBC webapp and the wuqiSpank webapp must run on the same machine in separate JVMs.  Specifically, steps 1 and 3 must run on the same machine.

* Step 1: Configure your JDBC webapp with a -D parameter to load the InTrace agent jar file.
* Step 2: Build wuqiSpank.jar
* Step 3: Start the wuqiSpank webapp with "java -jar wuqiSpank.jar".  This must run on the same machine as your JDBC webapp.  8080 is the default port.
* Step 4: Use a browser to view the graphical SQL traces.
* Step 5: Import the wuqiSpank pom.xml into Eclipse so you can make code changes and re-build.

## Step 1 -- InTrace Agent
1. Download [this file](http://intracesite.appspot.com/files/intrace-agent.jar) to a folder on the machine where your JDBC webapp runs.  
1. Add this parameter to your JDBC webapp:
```
-Dc:/myStuff/intrace-agent.jar[gzip-true
```

## Step 2 - Build wuqiSpank.jar

### Add 'special' jars to Local Maven Repo
Eventually, I'll try to get these into a Maven central repository, but for now you need to manually add these three jar files to your local Maven repository:
* ```mvn install:install-file -Dfile=mxgraph-core.jar -DgroupId=com.jgraph -DartifactId=mxgraph-core -Dversion=2.4.0.4 -Dpackaging=jar```
* ```mvn install:install-file -Dfile=intrace-agent.jar -DgroupId=org.intrace -DartifactId=agent -Dversion=31 -Dpackaging=jar```


### Build wuqiSpank.jar
1. Open a browser to ```https://github.com/eostermueller/wuqispank``` and "Download ZIP" (bottom right of page).
1. Unzip the file to new folder that we'll refer to as WUQISPANK_HOME
1. cd to ```WUQISPANK_HOME/wuqispank-master/wuqiSpank```
1. ```mvn test``` should produce this output:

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
1. ```mvn package``` should produce this output:

```
[INFO] 
[INFO] --- tomcat7-maven-plugin:2.0:exec-war-only (tomcat-run) @ wuqiSpank-war ---
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 11.072 s
[INFO] Finished at: 2014-05-04T09:08:57-06:00
[INFO] Final Memory: 26M/365M
[INFO] ------------------------------------------------------------------------
```

## Step 3 - Start the wuqiSpank web application
Step 3, above, creates wuqiSpank.jar in WUQISPANK_HOME/wuqispank-master/wuqiSpank/target.

1. Copy wuqiSpank.jar to the machine where your JDBC webapp is running.

1. Run ```java -jar target/wuqiSpank.jar```.  If the console appears to 'hang' with the following output, then the wuqiSpank web app is up and running.
```
********************************************************************
*** WARNING: Wicket is running in DEVELOPMENT mode.              ***
***                               ^^^^^^^^^^^                    ***
*** Do NOT deploy to your live server(s) without changing this.  ***
*** See Application#getConfigurationType() for more information. ***
********************************************************************
May 04, 2014 9:09:51 AM org.apache.coyote.AbstractProtocol start
INFO: Starting ProtocolHandler ["http-bio-8080"]
```

## Step 4 - User Browser to view graphical traces of JDBC SQL.

Open a browser to ```http://myserver.com:8080/wuqiSpank```, where myserver.com is the machine where ```java -jar wuqiSpank.jar``` is running.

## Step 5 - Eclipse
Open Eclipse.
Choose File / Import / Existing Maven Project
Point to WUQISPANK_HOME/wuqispank-master