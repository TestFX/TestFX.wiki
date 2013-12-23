## Index

 * Getting started
 * [Mouse control](Mouse_Control)
 * [Keyboard control](Keyboard_Control)
 * [Assertions](Assertions)
 * [Waiting](Waiting)
 * Specific controls
   * [TableViews](https://github.com/SmartBear/TestFX/blob/master/src/test/java/org/loadui/testfx/TableViewsTest.java)
   * [ListViews](https://github.com/SmartBear/TestFX/blob/master/src/test/java/org/loadui/testfx/ListViewsTest.java)
 * [Misc.](Misc)

## First things first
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