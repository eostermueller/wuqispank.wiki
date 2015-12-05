# Step 1: Install and Run

1. Download [wuqiSpank-0.08.jar](https://github.com/eostermueller/wuqispank/releases/download/Beta_0.08/wuqiSpank-0.08.jar) to your machine, assuming myserver.com

2. _**THIS REQUIRES JAVA 1.7**_.  Launch wuqiSpank web app by running  
`java -jar wuqiSpank-0.08.jar`. This prompt/shell will appear to 'hang' -- it must remain open/running.

3. On any machine you want, Test wuqiSpank by hitting this URL in your favorite browser: http://myserver.com:8080/wuqiSpank .  

4. Nothing much to see, right?  Read on to Step 2 to feed SQL to wuqiSpank.

# Step 2: Feeding SQL to wuqiSpank
If your SQL is not from a Java application use [Text File Import](Text File Import).

Otherwise, wuqiSpank can capture/trace SQL statements from your JDBC app using the following instructions.
For simplicity, these instructions assume that your JDBC app and the wuqiSpank you started above are on the exact same machine, myserver.com.

1. Download [intrace-agent.jar](http://intracesite.appspot.com/files/intrace-agent.jar) to myserver.com.

2. If you downloaded `intrace-agent.jar` to `c:\mypath`, add the following JVM parameter to the Java JDBC web app to be traced:  
    ```
    -javaagent:c:\mypath\intrace-agent.jar=[gzip-true[exit-stack-trace-true
    ```
3. Make sure the app you want to trace uses one of the [five supported JDBC drivers](Supported-JDBC-Drivers).

4. Exercise your JDBC web application, so wuqiSpank has some SQL to review.

5. View the SQL Sequence Diagrams at http://myserver.com:8080/wuqiSpank.  You must refresh your browser to see newly captured traces.

# Step 3: SQL Performance Graphs
After you finish the above instructions, wuqiSpank will show you SQL Sequence Diagrams, [like this](https://cloud.githubusercontent.com/assets/175773/7384195/864ce188-edf3-11e4-8435-b4af2654dc22.png).
The following shows how to graph response time and throughput metrics for all SQL executed in your applications, [like this](https://cloud.githubusercontent.com/assets/175773/11609722/4bed6b8e-9b54-11e5-9707-7aa9490724b0.png).

To simplify this doc, instructions assume that all four of the main components will all run on the same machine, using default port numbers.  Theses four components are:  the wuqiSpank web application, your SUT (system under test), InfluxDB and Grafana 

[This doc](https://github.com/eostermueller/wuqispank/wiki/Reference-To-web.xml-Configuration) shows how to deploy these components on separate machines and change port numbers, in case you have a conflict.

1. [Install InfluxDB](https://influxdb.com/docs/v0.9/introduction/installation.html).  Make sure the InfluxDB process is up and running on the default port, 8086.

2. [Install Grafana](docs.grafana.org/installation/).  Make sure the Grafana process is up and running on the default port, 3000.

3. Right click on [this link](https://raw.githubusercontent.com/eostermueller/wuqispank/master/wuqiSpank/src/main/resources/wuqiSpankSqlDash.json) to save a .json text file to your desktop.  

4. Browse to your newly installed Grafana, which is at http://localhost:3000.  Use [these instructions](https://github.com/grafana/grafana/wiki/Export-Import-Dashboards) to import the above .json file into Grafana as a 'Dashboard.'

5. You should now see SQL response time and throughput metrics [like this](https://cloud.githubusercontent.com/assets/175773/11609722/4bed6b8e-9b54-11e5-9707-7aa9490724b0.png).

# Step 4: Table Classification Meeting
wuqiSpank colors the background of certain tables to help developers remember the special needs of that kind of table.
So before working with wuqiSpank, developers (and perhaps a DBA) should meet to decided these two things.

1. Which tables should be cached because their data seldom changes?  [This page](https://github.com/eostermueller/wuqispank/wiki/Configuration-Reference#cache-for-static-data) details how to flag these 'static' tables as blue.

2. Which tables are the most likely to grow large in production? [This page](https://github.com/eostermueller/wuqispank/wiki/Configuration-Reference#watch-for-growth-in-a-select-n1-table) details how to flag these 'growth' tables as red.  Developers should take extra care to minimize these queries to the largest tables.  Perhaps the largest 10% of all tables should be included in this list.
# Configure <a id="config"></a>

Be sure to check out wuqiSpank's [[Commonly Used Configuration]].