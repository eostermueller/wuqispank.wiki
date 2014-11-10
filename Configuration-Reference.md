The wuqiSpank web.xml is located here:
```
.extract/webapps/wuqiSpank/WEB-INF/web.xml
```

The above ```.extract``` directory is created as a child directory of the 'current directory' when you launch ```java -jar wuqiSpank.jar```. This is how Tomcat unzips itself onto the file system ([documentation](https://tomcat.apache.org/maven-plugin-2.0/executable-war-jar.html) ).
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

# JDBC Driver <a id="jdbc_driver"></a>
This specifies which JDBC driver wuqiSpank will trace (by default, Oracle 11g is configured):
```
<context-param>
     <param-name>org.headlessintrace.jdbc.IJdbcProvider</param-name>
     <param-value>[choose a JdbcProviderClass from table below]</param-value>
</context-param>
```

JdbcProviderClass    | Tested With | Notes
--------|-----------|-----------
```org.headlessintrace.jdbc.OracleProvider```|11g|Default configuration
```org.headlessintrace.jdbc.MySqlProvider```|5.1.31|
```org.headlessintrace.jdbc.HsqldbProvider```|1.8.0.10|
```org.headlessintrace.jdbc.PostgresProvider```|9.2|
```org.headlessintrace.jdbc.Db2Provider```|10.5| Thanks to Craig Boyd for all the inTrace traces of activity from the DB2 JDBC driver.

### Roll Your Own <a id="roll_your_own">
If your JDBC driver is not listed above, you can also add 'roll your own' support, as follows.
The tricky part is discovering which classes in the JDBC driver .jar file work best with wuqiSpank.

```
  <context-param>
        <param-name>org.headlessintrace.jdbc.IJdbcProvider</param-name>
        <param-value>org.wuqispank.web.WebXmlConfigImpl</param-value>
    </context-param>
    <context-param>
        <param-name>java.sql.Statement.implementors</param-name>
        <!-- Use commas in the following to trace multiple class names that implement java.sql.Statement -->
        <param-value>oracle.jdbc.OracleStatement</param-value>
    </context-param>
    <context-param>
        <!-- Use commas in the following to trace multiple class names that implement java.sql.Connection -->
        <param-name>java.sql.Connection.implementors</param-name>
        <param-value>oracle.jdbc.driver.PhysicalConnection</param-value>
    </context-param>
```
# Export Dir
The only way to save your wuqiSpank traces to disk is by clicking the "Export to File" button.  Elsewise, _**the JDBC-captured traces will be lost**_ when you restart the wuqiSpank web app.  If the export-dir doesn't exist at startup, wuqiSpank will attempt to create it.

By default, exported traces are stored in the ```export-dir``` folder, which is a child folder of the directory where you started wuqiSpank.  For instance, if you started wuqiSpank in this folder:
```
c:\foo>java -jar wuqiSpank-?.??.jar
```
Then your export-dir will be in this location:
```
c:\foo\export-dir
```
You can change this by updating this configuration in web.xml (.extract/webapps/wuqiSpank/WEB-INF/web.xml):
```
<context-param>
        <param-name>export-dir</param-name>
        <param-value>c:/wuqiSpank/my-export-dir</param-value>
</context-param>	
```
# Cache for Static Data
Use this syntax in wuqiSpank web.xml:
```
<context-param>
        <param-name>csv-tables-that-should-be-cached</param-name>
        <param-value>physical_plant, product_cfg</param-value>
</context-param>	
```
..to highlight the table names 'physical_plant' and 'product_cfg' in blue (blue like a slow moving glacier).  See how the digit '4' is circled in blue, below?
Blue is wuqiSpank's 'reserved color' to indicate when a table with mostly 'static' data should be cached with a solution like EHCache.  When a developer see a blue table, they must insure that all the queries to it are backed by an in-memory cache.
![static-blue](https://cloud.githubusercontent.com/assets/175773/4971824/583cb048-68a1-11e4-8463-18e84cd18cdc.png)
# Watch for growth in a SELECT N+1 Table
Use this syntax in wuqiSpank web.xml:
```
<context-param>
        <param-name>csv-growth-tables</param-name>
        <param-value>big_ams</param-value>
</context-param>	
```
..to highlight the table name 'big_ams' in red.  See how the digit '9' is circled in red, below?
Red is wuqiSpank's 'reserved color' to indicate when a table with data that is frequently changing (INSERT included).  When a developer sees a red table, they must insure they they minimize queries to this table, because it will grow large, especially in production.
![dynamic-red](https://cloud.githubusercontent.com/assets/175773/4971821/507eba5e-68a1-11e4-9de8-0144b27a1129.png)