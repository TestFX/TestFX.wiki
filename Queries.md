> [Wiki](Home) ▸ [[Documentation]] ▸ **Queries**

**Overview:**

- [`lookup()`](#lookup) &mdash; Allows to query one or more `Node`s.


### `lookup()`

> Allows to query one or more `Node`s.

The basic usage of `lookup()` is to pass a `query` object to it and to specify whether to return one or more `Node`s.

~~~java
lookup(query)                             // returns a NodeQuery.
lookup(query).query()                     // returns a Node or null.
lookup(query).queryAll()                  // returns a Set<Node>.
lookup(query).tryQuery()                  // returns an Optional<Node>.
~~~



~~~java
lookup("Submit")                          // using the text of a labeled node.
lookup(".button")                         // using a CSS class.
lookup("#submitButton")                   // using a CSS id.
lookup(".tool-box #expander")             // using a CSS selector.
~~~

~~~java
lookup((Button b) -> b.isDefaultButton())     // using a predicate.
lookup(hasTableCell("foo"))                   // using a matcher.
~~~










### `point()`

~~~java
point(target)                             // returns a `PointQuery`.
~~~

~~~java
point("Submit")                           // using a text query.
point(".button")                          // using a CSS class query.
point("#submitButton")                    // using a CSS id query.
point(lookup(queryString))                // using a node query.
~~~

~~~java
point(100, 200)                           // using screen coordinates.
point(new Point2D(100, 200))              // using a screen position.
point(new BoundingBox(0, 0, 200, 400))    // using a screen area.
point(point(100, 200))                    // using a screen position query.
point(bounds(0, 0, 200, 400))             // using a screen area query.
~~~





### `bounds()`

### `offset()`

### `window()`

### `snapshot()`
