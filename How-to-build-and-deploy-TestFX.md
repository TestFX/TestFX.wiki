TestFX uses the Gradle build system 

- to compile, check and test its source code
- to assemble project binaries and 
- to publish them using to a Maven repository.

### Download the source code

~~~bash
$ git clone https://github.com/TestFX/TestFX
Cloning into 'TestFX'...
...
~~~

~~~bash
$ cd TestFX
~~~

### Compile, check and test the source code

~~~bash
./gradlew clean assemble check test
...
BUILD SUCCESSFUL
~~~~

### Assemble project binaries

~~~bash
$ ./gradlew clean jar sourceJar javadocJar
...
BUILD SUCCESSFUL
~~~

~~~bash
$ ls subprojects/testfx-core/build/libs
testfx-core-3.2.0.SNAPSHOT.jar
testfx-core-3.2.0.SNAPSHOT-javadoc.jar
testfx-core-3.2.0.SNAPSHOT-sources.jar
~~~~

### Publish them to the users local Maven repository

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


