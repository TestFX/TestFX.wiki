## Getting TestFX
To start using TestFX, simply add the following elements to your pom.xml file:
```XML
<dependency>
    <groupId>org.loadui</groupId>
    <artifactId>testFx</artifactId>
    <version>3.0.0-beta1</version>
</dependency>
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