## What Java/JDK version is used/required by the published artifacts?

Monifu targets `Java SE 6`, but this may change in future versions and support for `Java SE 6` is not guaranteed. 

According to Oracle's [Support Roadmap](http://www.oracle.com/technetwork/java/eol-135779.html), the end of life for supporting Java 6 has been in Feb 2013. Java 6 no longer receives any updates. The Scala compiler itself is on a path to support 

In a server-side context or on the desktop, depending on later versions, the dependency on Java SE 7 is not a problem. OpenJDK 7 is available in Ubuntu 12.04 LTS and is the `default-jdk` in Ubuntu 14.04 LTS. On the desktop it's available as a [download from Oracle](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html) for Windows, Linux, Solaris and OS X. For development purposes, you can manage multiple versions easily from the command-line with [JEnv](http://www.jenv.be/) or from within IntelliJ IDEA's [settings](http://www.jetbrains.com/idea/webhelp/configuring-global-project-and-module-sdks.html).  In the cloud, Google's App Engine runs with the Java 7 runtime and on Heroku you can [easily configure JDK 7](https://devcenter.heroku.com/articles/add-java-version-to-an-existing-maven-app) as dependency for your Java application.

If you have issues, please file a ticket.

### Does Monifu work on top of Android?

It should, as it targets the Java 1.6 bytecode version and standard library. However it hasn't been tested on Android yet - new issues and pull requests for an Android test-suite are welcome (maybe something based on [android-sdk-plugin](https://github.com/pfn/android-sdk-plugin) that runs the tests in the emulator).