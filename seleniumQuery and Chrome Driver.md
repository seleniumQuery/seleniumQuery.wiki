If you are having problems setting up ChromeDriver, make sure you check [ChromeDriver's official Selenium wiki](https://code.google.com/p/selenium/wiki/ChromeDriver).

To use Chrome as driver in seleniumQuery:

```java
// will look for chromedriver.exe at the classpath; at 
// the "webdriver.chrome.driver" system property or at the system PATH
$.driver().useChrome();
```
or
```java
// will look for the executable server in the given path. Path can be relative.
String chromeDriverPath = "C:\\myFiles\\chromedriver_evenRenamed.exe";
$.driver().useChrome().withPathToChromeDriverExe(chromeDriverPath);
```

`chromedriver.exe`'s latest version can be downloaded from [ChromeDriver download page](http://chromedriver.storage.googleapis.com/index.html).

