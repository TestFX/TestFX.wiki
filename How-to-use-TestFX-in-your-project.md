TestFX uses the Sonatype OSS Repository Hosting (Sonatype OSSRH) service to host its project binaries. Sonatype allows us to deploy production releases and development snapshots using the Maven repository format. 

To include project binaries in your classpath, you can either use a build system that understands the Maven repository format (e.g. Maven or Gradle) or directly download them from the repository.

## Production releases

Current production release is **3.1.2** (Feb 1, 2014). Releases are hosted at [Maven Central](http://central.maven.org/maven2/org/loadui/testFx/) and [Sonatype Releases](https://oss.sonatype.org/content/repositories/releases/org/loadui/testFx/).

**Using Gradle:**

~~~groovy
repositories {
    mavenCentral()
}

dependencies {
    testCompile group: "org.loadui", name: "testFx", version: "3.1.2"
}
~~~

**Via direct download:**

http://central.maven.org/maven2/org/loadui/testFx/3.1.2/

## Development snapshots

Current development snapshots are **4.0.0-SNAPSHOT** from branch `4.0-jdk8` and **3.2.0-SNAPSHOT** from branch `3.2-jdk7`. Snapshots are hosted at [Sonatype Snapshots](https://oss.sonatype.org/content/repositories/snapshots/org/testfx/).

**Using Gradle:**

~~~groovy
repositories {
    maven {
        url "https://oss.sonatype.org/content/repositories/snapshots/" 
    }
}

dependencies {
    testCompile group: "org.testfx", name: "testfx-core", version: "3.2.0-SNAPSHOT"
    // testCompile group: "org.testfx", name: "testfx-core", version: "4.0.0-SNAPSHOT"
}
~~~

**Via direct download:**

- https://oss.sonatype.org/content/repositories/snapshots/org/testfx/testfx-core/3.2.0-SNAPSHOT/
- https://oss.sonatype.org/content/repositories/snapshots/org/testfx/testfx-core/4.0.0-SNAPSHOT/
