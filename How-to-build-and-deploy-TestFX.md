_This wiki page is work in progress._

## Overview

TestFX uses the Gradle build system 

- to compile the source code and copy resource files,
- to resolve and download its compile and runtime dependencies,
- to check the code for errors, style and license headers,
- to run unit and integration tests and report results and coverage,
- to assemble project binaries incl. source and javadoc JARs and 
- to publish project binaries to a local or remote Maven repository.

## Source code

### Download from GitHub

You can download the source code either using the [`git` source code management system](http://git-scm.com/downloads) or directly via the [GitHub web user interface](https://github.com/TestFX/TestFX).

If you use the `git` command, clone the source code with:

~~~bash
$ git clone https://github.com/TestFX/TestFX
Cloning into 'TestFX'...
...
~~~

And switch the working directory to `TestFX`:

~~~bash
$ cd TestFX
~~~

### Build using Gradle

You can build the source code either using the [`gradle` build tool](http://www.gradle.org/downloads) or directly via the `gradlew` wrapper command.

The following commands compiles the code and copies the resources, checks the code style and license headers and runs unit and integration tests:

~~~bash
$ ./gradlew clean assemble check test
...
BUILD SUCCESSFUL
~~~~

## Project binaries

### Assemble

~~~bash
$ ./gradlew clean jar sourceJar javadocJar
...
BUILD SUCCESSFUL
~~~

~~~bash
$ ls subprojects/testfx-core/build/libs/
testfx-core-4.0.0-SNAPSHOT.jar
testfx-core-4.0.0-SNAPSHOT-javadoc.jar
testfx-core-4.0.0-SNAPSHOT-sources.jar
~~~~

### Publish to the users local Maven repository

~~~bash
$ ./gradlew publishToMavenLocal
...
BUILD SUCCESSFUL
~~~

~~~bash
$ ls ~/.m2/repository/org/testfx/testfx-core/4.0.0-SNAPSHOT/
maven-metadata-local.xml
testfx-core-4.0.0-SNAPSHOT.jar
testfx-core-4.0.0-SNAPSHOT.pom
testfx-core-4.0.0-SNAPSHOT-javadoc.jar
testfx-core-4.0.0-SNAPSHOT-sources.jar
~~~

### Publish to a remote Maven repository

~~~properties
// gradle.properties
group = org.testfx
version = 4.0.0-SNAPSHOT

sonatypeUrl = https://oss.sonatype.org/content/repositories/snapshots
sonatypeUsername = username
sonatypePassword = password
~~~

~~~bash
$ ./gradlew clean publish
...
BUILD SUCCESSFUL
~~~

https://oss.sonatype.org/content/repositories/snapshots/org/testfx/testfx-core/4.0.0-SNAPSHOT/

Error when `sonatypeUrl`, `sonatypeUsername` or `sonatypePassword` is incorrect:

~~~
$ ./gradlew clean publish
...
* What went wrong:
Execution failed for task ':testfx-core:publishMavenJavaPublicationToMavenRepository'.
> Failed to publish publication 'mavenJava' to repository 'maven'
...
BUILD FAILED
~~~

Error when Java version is incorrect:

~~~
$ ./gradlew clean publish
...
* What went wrong:
Execution failed for task ':testfx-core:compileJava'.
> invalid source release: 1.8
~~~