## How is Monifu's Rx implementation compared with others?

Monifu's Rx implementation was designed for safe processing of streams over asynchronous boundaries, the same purpose that [Iteratees](http://www.playframework.com/documentation/2.2.x/Iteratees) are trying to accomplish in Play Framework for example.

In the classic [Rx design](http://blogs.msdn.com/b/rxteam/archive/2010/10/28/rx-design-guidelines.aspx), implemented currently by Rx.NET and RxJava, back-pressure concerns were left as an exercise to the reader. This has prompted for example the initiation of the [Reactive Streams](http://www.reactive-streams.org/) project. Monifu's implementation addresses back-pressure concerns, while exposing an idiomatic Scala API and will be compatible with the Reactive Streams protocol once it's stabilizes.

Iteratees are overlapping in scope, however the focus there is on the composability of consumer (the Iteratee) and not the producer (the Enumerator). Iteratees are also not well suited for multicast producers (single data source, multiple consumers), whereas Rx Observables are designed for both unicast and multicast producers (i.e. cold observables and hot observables).

Monifu's implementation is also written in Scala and is cross-compiled (as a project goal) to [Scala.js](http://scala-js.org). It's not a complete implementation of Rx mind you - there's much left to implement, however the primary objective is for the implemented features to be stable and usable in real-world projects, therefore new features take a backseat to optimizing and stabilizing already implemented features.

## What Java/JDK version is required?

Monifu officially targets `Java SE 6`. This may change in future versions, so you cannot depend on this guarantee long-term. Unless otherwise noted, Monifu targets the default jvm backend of the latest Scala stable release. 

According to Oracle's [Support Roadmap](http://www.oracle.com/technetwork/java/eol-135779.html), the end of life for supporting Java 6 has been in Feb 2013. Java 6 no longer receives any updates. The Scala compiler itself is on a path to target specific features available from Java 7 and up.

In a server-side context or on the desktop, depending on later versions, the dependency on Java SE 7 is not a problem. OpenJDK 7 is available in Ubuntu 12.04 LTS and is the `default-jdk` in Ubuntu 14.04 LTS. On the desktop it's available as a [download from Oracle](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html) for Windows, Linux, Solaris and OS X. For development purposes, you can manage multiple versions easily from the command-line with [JEnv](http://www.jenv.be/) or from within IntelliJ IDEA's [settings](http://www.jetbrains.com/idea/webhelp/configuring-global-project-and-module-sdks.html).  In the cloud, Google's App Engine runs with the Java 7 runtime and on Heroku you can [easily configure JDK 7](https://devcenter.heroku.com/articles/add-java-version-to-an-existing-maven-app) as dependency for your Java application.

If you have issues with this, please file a ticket.

### Does Monifu work on top of Android?

It should, unless otherwise noted for individual sub-projects, as Monifu currently targets Java 1.6, though it has never been tested on top of Android - I'm not sure how big the demand for targeting Android is, so if you want to use Monifu on top of Android, please drop a note about it.