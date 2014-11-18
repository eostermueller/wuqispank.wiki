#### Change the wuqiSpank TCP Port
If one instance of wuqiSpank is already listening on 8080 (default port), launching a second will yield ```
java.net.BindException: Address already in use <null>:8080
```

The -httpPort parameter [documented here](https://github.com/eostermueller/wuqispank/wiki/wuqiSpank.jar-Command-Line-Parameters) shows how to change that.  This changes the port in the wuqiSpank browser URL.  For example, the URL ```http://foo.com:9191/wuqiSpank``` connects to the wuqiSpank instance launched with ```java -jar wuqiSpank.jar -httpPort 9191```.

