Need to make a wuqiSpank config change?
The parameters below can be configured in the [wuqiSpank web.xml file](Getting Started).
# JDBC Driver <a id="jdbc_driver"></a>
This specifies which JDBC driver wuqiSpank will trace (by default, Oracle 11g is configured):
```
  <context-param>
        <param-name>org.headlessintrace.jdbc.IJdbcProvider</param-name>
        <param-value> [ add value from the name column below ] </param-value>
    </context-param>
```

Name    | Tested With | Notes
--------|-----------|-----------
```org.headlessintrace.jdbc.OracleProvider```|11g|Default configuration
```org.headlessintrace.jdbc.MySqlProvider```|5.1.31|
```org.headlessintrace.jdbc.HsqldbProvider```|1.8.0.10|
```org.headlessintrace.jdbc.PostgresProvider```|9.2|

### Roll Your Own <a id="roll_your_own">
If your JDBC driver is not listed above, you can also add 'roll your own' support, as follows:
```
  <context-param>
        <param-name>org.headlessintrace.jdbc.IJdbcProvider</param-name>
        <param-value>org.wuqispank.web.WebXmlConfigImpl</param-value>
    </context-param>
    <context-param>
        <param-name>java.sql.Statement.implementors</param-name>
        <param-value>oracle.jdbc.OracleStatement</param-value>
    </context-param>
    <context-param>
        <param-name>java.sql.Connection.implementors</param-name>
        <param-value>oracle.jdbc.driver.PhysicalConnection</param-value>
    </context-param>
```