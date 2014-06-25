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
The `scroll` method takes a [`javafx.geometry.VerticalDirection`](http://docs.oracle.com/javafx/2/api/javafx/geometry/VerticalDirection.html) as second argument.

| Example                      | Description                                      |
| -----------------------------|:------------------------------------------------ |
| `scroll( UP )`          | Scroll the mouse-wheel up one "notch".                |
| `scroll( 3, DOWN )`     | Scroll down three "notches".                          |