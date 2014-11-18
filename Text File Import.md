# Text File Import

wuqiSpank can capture/trace SQL from your Java/JDBC driver, as [detailed here](https://github.com/eostermueller/wuqispank/wiki/Getting-Started#step-2-feeding-sql-to-wuqispank).

Don't use java?  No worries.  The following shows how to import SQL statements from a simple text file into wuqiSpank:

1. Add SQL to a text file with the .sqltxt extension.
2. Delimit the SQL with semicolons
3. Copy the file to the wuqiSpank [Export Dir](https://github.com/eostermueller/wuqispank/wiki/Reference-To-web.xml-Configuration#export-dir).
4. Refresh your browser for your wuqiSpank URL: http://myserver.com:8080/wuqiSpank

When tracing from a live java application, all SQL from a single server round trip are grouped together.
Optionally (and with .sqltxt only), you can get this same grouping with a .sqltxt file by separating multiple statements with a tilde (~).  Each .sqltxt file can have multiple tildes.

See below for detail on all three supported import formats.

# Supported Import Formats
In all, wuqiSpank supports three import formats.

| File Extension | Name   | Description |
|----------------|--------|-------------|
|*.sqltxt        | Raw SQL Text | Text files with SQL statements.  Semi-colons (;) delimit the SQL statements.  Tildes (~) delimit groups of SQL |
|*.dtpp          | [DynaTrace](http://dynaTrace.com) PurePath XML| Copy and paste XML from DynaTrace PurePaths|
|*.inTrace       | [inTrace](http://mchr3k.github.io/org.intrace/) event file| Capture raw event text from inTrace into a text file using the [\[out-file-true](https://github.com/eostermueller/headlessInTraceClient/wiki/Parameters-for-intrace-agent.jar#reference) parameter.  This is helpful for adding support for a new JDBC driver, other than the ones detailed [here](https://github.com/eostermueller/wuqispank/wiki/Configuration-Reference#jdbc-driver-).   |