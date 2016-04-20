## Goals

- Integrate TestFX into a JavaFX project.
- Write a simple JavaFX application class.
- Write a simple TestFX application test class.

## Dependencies

~~~
╔═════════╗    ╔══════════════╗    ╔═════════════════╗    ╔══════════╗
║ project ║╌╌╌╌║ build system ║╌╌╌╌║ artifact hoster ║╌╌╌╌║ artifact ║
╚═════════╝    ╚══════════════╝    ╚═════════════════╝    ╚══════════╝ 
~~~

- integration method: TestFX can be integrated in two ways into a JavaFX project.
- Automatic: A build tool with artifact management like Gradle or Maven can be used.
- Manual: The jar files can be downloaded manually and put into a IDE project or Ant build script.

| Group Id | Artifact Id | Version |
| org.testfx | testfx-core | 4.0.4-alpha |
| org.testfx | testfx-junit | 4.0.4-alpha |
| org.testfx | openjfx-monocle | 8u20-b20 |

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

~~~
          ┌─ primary stage
          │
FxToolkit.registerPrimaryStage();
FxToolkit.setupApplication(ClickApplication.class);
                           │
                           └─ application
~~~

~~~
              ┌─ robot method
              │
new FxRobot().clickOn(".button");
                      │
                      └─ node query
~~~

~~~
         ┌─ assertion method   ┌─ matcher
         │                     │
FxAssert.verifyThat(".button", hasText("clicked!");
                    │
                    └─ node query
~~~


