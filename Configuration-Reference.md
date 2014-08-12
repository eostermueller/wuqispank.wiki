Need to make a wuqiSpank config change?
The parameters below can be configured in the [wuqiSpank web.xml file](Getting Started).
# JDBC Driver <a id="jdbc_driver"></a>
This specifies which JDBC driver wuqiSpank will trace (by default, Oracle 11g is configured):
```
  <context-param>
        <param-name>org.headlessintrace.jdbc.IJdbcProvider</param-name>
        <param-value> see table below </param-value>
    </context-param>
```

Name    | Tested With Version | Notes
--------|-----------|-----------
```<param-value>org.headlessintrace.jdbc.OracleProvider</param-value>```|11g|
```<param-value>org.headlessintrace.jdbc.MySqlProvider</param-value>```|5.1.31|
```<param-value>org.headlessintrace.jdbc.HsqldbProvider</param-value>```|1.8.0.10|
```<param-value>org.headlessintrace.jdbc.PostgresProvider</param-value>```|9.2|


```
  <context-param>
        <param-name>org.headlessintrace.jdbc.IJdbcProvider</param-name>
        <!--  <param-value>org.headlessintrace.jdbc.HsqldbProvider</param-value> -->
        <!-- <param-value>org.headlessintrace.jdbc.PostgresProvider</param-value> -->
        <param-value>org.wuqispank.web.WebXmlConfigImpl</param-value>
    </context-param>

```