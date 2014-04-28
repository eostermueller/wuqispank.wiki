## Local Repo
Eventually, I'll try to get these into a Maven central repository, but for now you need to manually add these three jar files to your local Maven repository:
* ```mvn install:install-file -Dfile=mxgraph-core.jar -DgroupId=com.jgraph -DartifactId=mxgraph-core -Dversion=2.4.0.4 -Dpackaging=jar```
* ```mvn install:install-file -Dfile=intrace-agent.jar -DgroupId=org.intrace -DartifactId=agent -Dversion=31 -Dpackaging=jar```
* ```mvn install:install-file -Dfile=headlessInTraceClient-1.0.jar -DgroupId=org.intrace -DartifactId=headlessInTraceClient -Dversion=1.0 -Dpackaging=jar```