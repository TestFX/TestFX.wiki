TestFX uses the Gradle build system to compile its source code, assemble project binaries and deploy them using the Maven repository format.

### Download the source code

~~~bash
$ git clone https://github.com/TestFX/TestFX
$ cd TestFX
~~~

### Assemble project binaries

~~~bash
$ gradlew clean jar sourceJar javadocJar
...
BUILD SUCCESSFUL
~~~

~~~bash
$ ls subprojects/testfx-core/build/libs
testfx-core-3.2.0.SNAPSHOT.jar
testfx-core-3.2.0.SNAPSHOT-javadoc.jar
testfx-core-3.2.0.SNAPSHOT-sources.jar
~~~~
