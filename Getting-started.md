## Getting TestFX
To start using TestFX, simply add the following elements to your pom.xml file:
```xml
<dependency>
    <groupId>org.loadui</groupId>
    <artifactId>testFx</artifactId>
    <version>3.1.0</version>
</dependency>
```

*Notice: It is recommended to use release `v3.1.0`, since `v3.1.2` has some issues with `ThreadDeath` exception.*

## Setup
We start by creating a new class that extends `GuiTest`. Since GuiTest is abstract, our IDE will prompt us to implement the abstract method `getRootNode`:
```java
public class LoginTest extends GuiTest
{
   public Parent getRootNode()
   {
      //TODO
   }
}
```

## Creating tests
This is generally how your TestFX test classes will look like:
```java
class MyTest extends GuiTest {
  public Parent getRootNode() {
    return nodeUnderTest;
  }

  @Test
  public static void nodeUnderTest_should_behaveInAParticularWay() {
    // Test logic goes here.
  }
}
```
For examples of real-world tests using TestFX, see [the GUI tests for LoadUI at Github][1].

[1]: https://github.com/SmartBear/loadui/tree/master/loadui-project/loadui-fx-interface/src/test/java/com/eviware/loadui/ui/fx "GUI tests in LoadUI"