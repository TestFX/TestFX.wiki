## First things first
To be able to use TestFX in your test, you have to either let your test class extend `GuiTest`:
```java
class MyTest extends GuiTest {
  ...
}
```

...or instantiate a `GuiTest` to a field or variable.

## Controlling the Mouse

### Clicking 
Clicking is done using the methods `click`, `doubleClick` or `rightClick`. All these methods can be used in the following ways:

| Example                          | Description                      |
| -------------                    |:---------------------------------|
| `click( "Cancel" )`              | Text of a Labeled node           |
  `click( ".tool-box #expander" )` | CSS selector                     | 
  `click( myNode )`                | Any JavaFX Node                  |
  `click( 90, 205 )`               | Click an X-Y coordinate          |
  `click()`                        | Click at current cursor position |  

### Moving
Moving is done in the same way as clicking, but using the method `moveMouseTo()`.

### Drag-n-drop
Drag-n-drop supports the same arguments as `click` and can be done in these ways:

| Example                      | Description                                      |
| -----------------------------|:------------------------------------------------ |
| `drag( a ).to( b )`          | Drag _a_ to _b_.                                 |
  `drag( a ).via( b ).to( c )` | Drag _a_, via _b_, to _c_.                       | 
  `drag( a ).by( 30, 55 )`     | Using a geometric vector (length and direction). |

### Scrolling
| Example                      | Description                                      |
| -----------------------------|:------------------------------------------------ |
| `scroll( Direction.UP )`     | Scroll the mouse-wheel up.                       |

## Controlling the Keyboard
| Example                 | Description                               |
| ------------------------|:----------------------------------------- |
| `type("Hello world")` | Type _"Hello world"_.                     |
  `push(KeyCode.ENTER)` | Push the enter key.                       |
  `hold(KeyCode.SHIFT)` |                        |
  `release(KeyCode.SHIFT)` |                        |

## Assertions
TestFX provides a few Hamcrest matchers that can be used like this:

| Example                                             | Description                               |
| ----------------------------------------------------|:----------------------------------------- |
| `assertThat( "My folder", contains( 3, ".file" ) )` |                    |
| `assertThat( "My folder", contains( "#back-button" ) )` |                    |

There is also the `assertNodeExists` method:

| Example                                             | Description                               |
| ----------------------------------------------------|:----------------------------------------- |
| `assertNodeExists( hasLabel( "Recycle Bin" ) )` | `assertNodeExists( Predicate<Node> )`         |
| `assertNodeExists( hasLabel( endsWith("FX") ) )` |                       |

And finally, there are some Predicates that can be useful:

| Example                                             | Description                               |
| ----------------------------------------------------|:----------------------------------------- |
| `hasLabel( String )` |          |
| `hasLabel( Matcher<String> )` | Any [`org.hamcrest.Matcher<String>`](http://hamcrest.org/JavaHamcrest/javadoc/1.3/org/hamcrest/Matchers.html)       |

## Miscellaneous
### Finding Nodes
TestFX can find nodes for you. The method `findAll` will return an `Iterable<Node>` and `find` will return the first match. They both accept the following types of arguments:

| Example                                            | Description                      |
| -------------                                      |:---------------------------------|
| `Node cancelButton = find( "Cancel" )`             | Text of a Labeled node.     |
  `Node n = find( ".tool-box #expander" )`            | CSS selector.             | 
  `Node<Iterable> yellowNodes = findAll( isYellow )` | Node that conforms to a Guava Predicate<Node>.  |

### Sleeping
There are also the `sleep` and `sleepUntil` methods:

| Example                         | Description                      |
| --------------------------------|:---------------------------------|
| `sleep(5, Duration.SECONDS)`     | Time duration.                   |
  `sleepUntil("Task completed!")`  | Node Label or CSS selector.      | 
  `sleepUntil(allBottlesAreEmpty)` | Guava Predicate.                 | 