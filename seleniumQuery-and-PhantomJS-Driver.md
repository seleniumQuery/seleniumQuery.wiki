This page should contain instructions about how to use PhantomJS with seleniumQuery.

To set PhantomJS as driver in seleniumQuery:

```java
// will look for phantomjs.exe at the classpath; at 
// the "phantomjs.binary.path" system property or at the system PATH
$.driver().usePhantomJS();
```
or
```java
// will look for the executable server in the given path. Path can be relative.
String phantomJsPath = "C:\\myFiles\\phantomjs_evenRenamed.exe";
$.driver().usePhantomJS().withPathToPhantomJsExe(phantomJsPath );
```