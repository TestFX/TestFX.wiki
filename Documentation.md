## Index

 * Getting started
 * Mouse control
 * Keyboard control
 * Assertions
 * Waiting
 * Specific controls
   * [TableViews](https://github.com/SmartBear/TestFX/blob/master/src/test/java/org/loadui/testfx/TableViewsTest.java)
   * [ListViews](https://github.com/SmartBear/TestFX/blob/master/src/test/java/org/loadui/testfx/ListViewsTest.java)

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

## Controlling the Mouse

### Clicking 
Clicking is done using the methods `click`, `doubleClick` or `rightClick`. All these methods can be used in the following ways:

| Example                                     | Description                             |
| -------------                               |:----------------------------------------|
| `click( "Cancel" )`                         | Text of a Labeled node                  |
  `click( ".tool-box #expander" )`            | CSS selector                            | 
  `click( myNode )`                           | A JavaFX Node                           |
  `click( (Button b) -> b.isCancelButton() )` | A lambda expression (Java 8 only)       |
  `click( 90, 205 )`                          | Click an X-Y coordinate                 |
  `click( aMatcher)`                          | Click a node matching a [Matcher](Matchers) |
  `click()`                                   | Click at current cursor position        |  

### Moving
Moving is done in the same way as [clicking](Documentation#clicking), but using the `move` keyword instead. In addition, you can use `moveBy`:

| Example                          | Description                             |
| -------------                    |:----------------------------------------|
| `moveBy( 15, -70 )`              | Move the cursor by an X-Y amount (starting from its current position).       |

### Drag-n-drop
Drag-n-drop supports the same arguments as [click](Documentation#clicking) and can be done in these ways:

| Example                      | Description                                      |
| -----------------------------|:------------------------------------------------ |
| `drag( a ).to( b )`          | Drag _a_ to _b_.                                 |
  `drag( a ).via( b ).to( c )` | Drag _a_, via _b_, to _c_.                       | 
  `drag( a ).by( 30, 55 )`     | Using a geometric vector (length and direction). |

### Scrolling
The `scroll` method takes a [`javafx.geometry.VerticalDirection`](http://docs.oracle.com/javafx/2/api/javafx/geometry/VerticalDirection.html) as first argument.

| Example                      | Description                                      |
| -----------------------------|:------------------------------------------------ |
| `scroll( UP )`          | Scroll the mouse-wheel up one "notch".                |
| `scroll( DOWN, 3 )`     | Scroll down three "notches".                          |

## Controlling the Keyboard

| Example                 | Description                               |
| ------------------------|:----------------------------------------- |
| `type("Hello world")` | Type _"Hello world"_.                     |
  `push(ENTER)` | Push the enter key ([`javafx.scene.input.KeyCode.ENTER`][2]).                       |
  `push(CONTROL, A)` | Push Ctrl+A.                   |
  `hold(SHIFT)` |                        |
  `release(SHIFT)` |                        |

## Assertions
TestFX provides a few Hamcrest matchers that can be used like this:

| Example                                             | Description                               |
| ----------------------------------------------------|:----------------------------------------- |
| `verifyThat( "My folder", contains( 3, ".file" ) )` | Hamcrest [Matcher](Matchers) |
| `verifyThat( myNode, contains( "#back-button" ) )` | Hamcrest [Matcher](Matchers) |
| `verifyThat( ".dialog .button", (Button b) -> b.isDefaultButton() )` |  Lambda expression         |

The method `verifyThat` is identical to JUnit's `assertThat`, except that `verifyThat` documents a failed test with a screenshot.


There is also the `assertNodeExists` method:

| Example                                             | Description                               |
| ----------------------------------------------------|:----------------------------------------- |
| `assertNodeExists( hasLabel( "Recycle Bin" ) )` | assertNodeExists( [Matcher](Matchers) )         |
| `assertNodeExists( hasLabel( endsWith("FX") ) )` | `hasLabel( Matcher<String> )`                     |

## Miscellaneous
### Finding Nodes
TestFX can find nodes for you. The method `findAll` will return an `Set<Node>` and `find` will return the first match. They both accept the following types of arguments:

| Example                                            | Description                      |
| -------------                                      |:---------------------------------|
| `Node cancelButton = find( "Cancel" )`             | Text of a Labeled node.     |
  `Node n = find( ".tool-box #expander" )`           | CSS selector.             | 
  `ListView l = find( (ListView l) -> l.getItems().size() > 5 )` | Lambda expression.  |
  `Set<Node> yellowNodes = findAll( isYellow )` | Node that conforms to a [Matcher](Matchers).  |

### Waiting
There are also the `sleep` and `waitUntil` methods:

| Example                         | Description                      |
| --------------------------------|:---------------------------------|
| `sleep(5, SECONDS)`     | [TimeUnit](http://docs.oracle.com/javase/7/docs/api/java/util/concurrent/TimeUnit.html)                   |
  `waitUntil("Task completed!")`  | Node Label or CSS selector      | 
  `waitUntil(statusBar, hasText("Idle"))` | waitUntil(Node, [Matcher](Matchers))         | 
  `waitUntil("#ok-button", is( visible() )` | waitUntil(String, [Matcher](Matchers))         |
  `waitUntil(numberOf(".player"), is( 3 )` | waitUntil(Callable, [Matcher](Matchers))         |
  `waitUntil(myTextField, (TextField t) -> !t.isDisabled()` | waitUntil(Node, Predicate)         |

The `waitUntil` methods have an optional third timeout argument.

[1]: https://github.com/SmartBear/loadui/tree/master/loadui-project/loadui-fx-interface/src/test/java/com/eviware/loadui/ui/fx "GUI tests in LoadUI"
[2]: http://docs.oracle.com/javafx/2/api/javafx/scene/input/KeyCode.html#ENTER