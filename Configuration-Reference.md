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