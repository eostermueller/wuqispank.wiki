Here are instructions for building wuqiSpank.
To install and run wuqiSpank, [go here](Getting-Started).

## Prerequisites
* 1.7 JDK (required to get ConcurrentLinkedDeque)
* [Maven](http://maven.apache.org/guides/getting-started/maven-in-five-minutes.html)
* Eclipse (Optional).
* [Eclipse M2E Plugin](http://www.himainc.com/files/m2e.pdf) (Optional).
* A JDBC application (normally a web application like [Java PetStore](http://www.oracle.com/technetwork/java/index-136650.html)) that you want to trace. (Optional).


### Add 'special' jar to Local Maven Repo
To get around the following build error, email me at eostermueller a-t g-m-a-i-l d.o.t c#o#m, and I'll set you up with the last dependency you'll need.
```
ERROR] Failed to execute goal on project wuqiSpank-war: Could not resolve dependencies for project org.wuqiSpank:wuqiSpank-war:war:1: Could not find artifact com.github.eostermueller:graph-lib:jar:2.4.0.4 in central (http://repo.maven.apache.org/maven2) -> [Help 1]
```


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