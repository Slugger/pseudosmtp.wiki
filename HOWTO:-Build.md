### Prereqs
* [Git](http://git-scm.com/downloads) client
* [JDK 7](http://www.oracle.com/technetwork/java/javase/downloads/index.html)<sup>1</sup>
* [Gradle 2.2.1+](http://www.gradle.org)

Make sure your system's `JAVA_HOME` environment variable is set and pointing to the root of your JDK installation.  Life is also easier/nicer if the gradle executable is located on your system path.  If it's not then you may have to prefix the `gradle` command with its full path in the example commands below.

### Clone the repository
Clone the [psmtp git repository](https://github.com/Slugger/pseudosmtp) to your system.  Details on that left to github docs.

### Build
To produce the binary deliverable, simply go to the base directory of your cloned repo and run one of the following:

```
$ gradle
```
This will produce the packaged war file suitable for deployment in your favourite J2EE container.  The war file will be located in `build/libs/`.

```
$ gradle -b standalone.gradle
```
This will produce the packaged zip distribution of the standalone version of psmtp.  The zip file will be located in `build/distributions/`.

---
<sup>1</sup> Code is written with and targeted for Java 7, this is the minimum version required to build and run psmtp.  Java 8 may or may not work; no testing has been done with Java 8 at this time.