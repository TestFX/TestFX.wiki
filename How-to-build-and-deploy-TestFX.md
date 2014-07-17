## Overview

TestFX uses the Gradle build system 

- to compile, check and test its source code
- to assemble project binaries and 
- to publish them using to a Maven repository.

## Source code

### Download

~~~bash
$ git clone https://github.com/TestFX/TestFX
Cloning into 'TestFX'...
...
~~~

~~~bash
$ cd TestFX
~~~

### Compile, check and test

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
testfx-core-3.2.0.SNAPSHOT.jar
testfx-core-3.2.0.SNAPSHOT-javadoc.jar
testfx-core-3.2.0.SNAPSHOT-sources.jar
~~~~

### Publish to the users local Maven repository

~~~bash
$ ./gradlew publishToMavenLocal
...
BUILD SUCCESSFUL
~~~

~~~bash
$ ls ~/.m2/repository/org/testfx/testfx-core/3.2.0.SNAPSHOT/
maven-metadata-local.xml
testfx-core-3.2.0.SNAPSHOT.jar
testfx-core-3.2.0.SNAPSHOT.pom
testfx-core-3.2.0.SNAPSHOT-javadoc.jar
testfx-core-3.2.0.SNAPSHOT-sources.jar
~~~

### Publish to a remote Maven repository

~~~properties
// gradle.properties
group = org.testfx
version = 3.2.0.SNAPSHOT

sonatypeUrl = https://oss.sonatype.org/content/repositories/snapshots
sonatypeUsername = username
sonatypePassword = password
~~~

~~~bash
$ ./gradlew clean publish
...
BUILD SUCCESSFUL
~~~

https://oss.sonatype.org/content/repositories/snapshots/org/testfx/testfx-core/3.2.0.SNAPSHOT/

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