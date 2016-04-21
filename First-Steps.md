> [Wiki](Home) ▸ [[Documentation]] ▸ **First Steps**

## Goals

- Integrate TestFX into a JavaFX project.
- Write a simple JavaFX application class.
- Write a simple TestFX application test class.

## Integration

### Artifacts

~~~
              gradle ─┐  ┌─ maven    central ─┐  ┌─ jcenter          ┌─ jar
                      │  │                    │  │                   │
╔═════════╗      ╔══════════════╗      ╔═════════════════╗      ╔══════════╗
║ project ║╌╌╌╌╌╌║ build system ║╌╌╌╌╌╌║ artifact hoster ║╌╌╌╌╌╌║ artifact ║
╚═════════╝      ╚══════════════╝      ╚═════════════════╝      ╚══════════╝
                      │  │                    │  │                  │  │    
                 ant ─┘  └─ ide      bintray ─┘  └─ github     src ─┘  └─ javadoc
~~~
> Figure 1: Add artifacts to a project.



- integration method: TestFX can be integrated in two ways into a JavaFX project.
- Automatic: A build tool with artifact management like Gradle or Maven can be used.
- Manual: The jar files can be downloaded manually and put into a IDE project or Ant build script.

### Modules

~~~groovy
testCompile(group: "org.testfx", name: "testfx-core", version: "4.0.4-alpha")
testCompile(group: "org.testfx", name: "testfx-junit", version: "4.0.4-alpha")
testCompile(group: "org.testfx", name: "openjfx-monocle", version: "8u20-b20")
~~~

- artifact hoster (bintray, bintray jcenter, sonatype central)
- Module structure (testfx-core, testfx-junit)
- Package structure (org.testfx.api, org.testfx.framework.junit)

## Simple JavaFX application

- user interface hierarchy (spatial)
- code structure (spatial)
- process (temporal)

~~~java


~~~

## Simple TestFX application test



- transformation (metamorphosis)



----

~~~java
          ┌─ primary stage
          │
FxToolkit.registerPrimaryStage();
FxToolkit.setupApplication(ClickApplication.class);
                           │
                           └─ application
~~~

~~~java
              ┌─ robot method
              │
new FxRobot().clickOn(".button");
                      │
                      └─ node query
~~~

~~~java
         ┌─ assertion method   ┌─ matcher
         │                     │
FxAssert.verifyThat(".button", hasText("clicked!");
                    │
                    └─ node query
~~~
