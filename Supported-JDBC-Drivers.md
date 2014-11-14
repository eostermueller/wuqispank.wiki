wuqiSpank (starting with 0.07) supports the following JDBC drivers.  No config changes are required to switch from one driver to a different one.  If you'd like to experiment with adding support for some other JDBC driver, start with [https://github.com/eostermueller/wuqispank/wiki/Advanced-Configuration#roll-your-own-](these instructions).

JdbcProviderClass    | Tested With | Notes
--------|-----------|-----------
```org.headlessintrace.jdbc.OracleProvider```|11g|Default configuration
```org.headlessintrace.jdbc.MySqlProvider```|5.1.31|
```org.headlessintrace.jdbc.HsqldbProvider```|1.8.0.10|
```org.headlessintrace.jdbc.PostgresProvider```|9.2|
```org.headlessintrace.jdbc.Db2Provider```|10.5| Thanks to Craig Boyd for all the inTrace traces of activity from the DB2 JDBC driver.
