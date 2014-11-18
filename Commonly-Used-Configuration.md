#### Change the wuqiSpank TCP Port
If one instance of wuqiSpank is already listening on 8080 (default port), launching a second will yield ```
java.net.BindException: Address already in use <null>:8080
```

The -httpPort parameter [documented here](wuqiSpank.jar Command Line Parameters) shows how to change that.

