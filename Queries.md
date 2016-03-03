> [Wiki](Home) ▸ [[Documentation]] ▸ **Queries**

## `lookup()`

> Allows to query one or more `Node`s.

### Basic usage

The basic usage of `lookup()` is to pass a `query` object to it and to specify whether to return one or more `Node`s.

~~~java
lookup(query)                             // returns a node query.
lookup(query).query()                     // returns a node or null.
lookup(query).queryAll()                  // returns a set of nodes.
lookup(query).tryQuery()                  // returns an optional node.
~~~

It is possible to use a string as `query` object.

~~~java
lookup("Cancel")                          // using the text of a labeled node.
lookup(".button")                         // using the CSS class of nodes.
lookup("#cancelButton")                   // using the CSS id of a node.
lookup(".tool-box #expander")             // using a whole CSS selector.
~~~

For more detailed queries an existing `matcher` or a custom `predicate` can be used.

~~~java
lookup(hasText("Cancel"))                 // using a matcher.
lookup((Button b) -> b.isCancelButton())  // using a predicate.
~~~

### Using other root `Node`s

~~~java
fromAll().lookup(query)                   // using the roots of all windows.
from(node).lookup(query)                  // using a single node as root.
from(node, otherNode).lookup(query)       // using multiple nodes as roots.
from(rootNode(node)).lookup(query)
from(rootNode(scene)).lookup(query)
from(rootNode(stage)).lookup(query)
~~~

~~~java
lookup(query).match(matcher)
lookup(query).match(predicate)
from(listView).lookup(".list-cell").nth(3)
~~~


## `point()`

> Allows to query a `Point2D`.

~~~java
point(target)                             // returns a `PointQuery`.
~~~

~~~java
point("Submit")                           // using a text query.
point(".button")                          // using a CSS selector.
point(lookup(queryString))                // using a node query.
~~~

~~~java
point(100, 200)                           // using screen coordinates.
point(new Point2D(100, 200))              // using a screen position.
point(new BoundingBox(0, 0, 200, 400))    // using a screen area.
point(point(100, 200))                    // using a screen position query.
point(bounds(0, 0, 200, 400))             // using a screen area query.
~~~


~~~java
offset(point, 100, 200)
~~~


## `bounds()`

## `window()`

## `snapshot()`
