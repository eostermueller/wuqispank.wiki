When you launch 

```
java -jar wuqiSpank.jar [optional parameters]
```
both the wuqiSpank war file and Tomcat unzip to a ```.extract``` folder (as a child of the current directory) and Tomcat launches the wuqiSpank webapp.  This wiki page documents the ```[optional parameters]``` supported when you invoke this command.
To show the command line parameters, type this at a prompt:
```
java -jar wuqiSpank.jar --help
```
...and you'll get the following list of parameters, which are implemented by [this source file](http://svn.apache.org/repos/asf/tomcat/maven-plugin/trunk/tomcat7-war-runner/src/main/java/org/apache/tomcat/maven/runner/Tomcat7RunnerCli.java).  [This page](http://tomcat.apache.org/maven-plugin-2.2/tomcat7-maven-plugin/) details the dark magic used to create wuqiSpank.jar.  
```
usage: java -jar [path to your exec war jar]
 -ajpPort <ajpPort>                     ajp port to use
 -clientAuth                            enable client authentication for
                                        https
 -D <arg>                               key=value
 -extractDirectory <extractDirectory>   path to extract war content,
                                        default value: .extract
 -h,--help                              help
 -httpPort <httpPort>                   http port to use
 -httpProtocol <httpProtocol>           http protocol to use: HTTP/1.1 or
                                        org.apache.coyote.http11.Http11Nio
                                        Protocol
 -httpsPort <httpsPort>                 https port to use
 -keyAlias <keyAlias>                   alias from keystore for ssl
 -loggerName <loggerName>               logger to use: slf4j to use slf4j
                                        bridge on top of jul
 -obfuscate <password>                  obfuscate the password and exit
 -resetExtract                          clean previous extract directory
 -serverXmlPath <serverXmlPath>         server.xml to use, optional
 -uriEncoding <uriEncoding>             connector uriEncoding default
                                        ISO-8859-1
 -X,--debug                             debug
```