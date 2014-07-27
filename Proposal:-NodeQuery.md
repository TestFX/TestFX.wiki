_This proposal is work-in-progress._

## Examples

### Robots

Robot methods that use screen coordinates need to retrieve `Node`s to simulate their user
interactions (e.g. `clickOn("Login")`).

~~~java
// Example 1-a.
query().from(rootsOfWindows(allWindows))
       .select(bySelector("#loginButton"))
       .where(counterForNodes)
       .where(isVisible())
       .where(counterForVisibleNodes)
       .queryFirst();
~~~

Example 1-a illustrates how `clickOn("#loginButton")` would retrieve a `Node` using `NodeQuery`.

- `query()`: Returns a reference to an implementation of `NodeQuery`.
- `from(rootsOfWindows(allWindows))`: Provides the parent `Node`s to search from. It uses the root
  `Node`s from all `Window`s. If no parent `Node`s where provides, robots will generally assume to 
  search within all `Window`s.
- `select(bySelector("#loginButton"))`: Search for the selector `#loginButton` within all parent
  `Node`s.
- `where(counterForNodes).where(...)`: Only retrieve visible `Node`s. Robots will fail with an
  `Exception` (i.e. `NoNodesFoundException` or `NoNodesVisibleException`), if no visible `Node`s to 
  interact with were found. Count how many `Node`s were found for a potential `Exception` message.
- `queryFirst()`: Interrupt the search when a `Node` was found and return it in an `Optional`. 
  Otherwise return `Optional.absent()`.

~~~java
// Example 1-b.
query().from(rootsOfWindows(allWindows))
       .select(byPredicate(hasText("Login")))
       .where(counterForNodes)
       .where(isVisible())
       .where(counterForVisibleNodes)
       .queryFirst();
~~~

Example 1-b illustrates how `clickOn("Login")` would retrieve a `Node` using `NodeQuery`.

- `select(byPredicate(hasText("Login")))`: Search for `Node`s with the text `Login` within
  all parent `Node`s.

### Matchers

Matcher methods need to retrieve `Node`s to verify their state (e.g. `verifyThat("#desktop", 
contains(0, ".file"))`).

~~~java
// Example 2-a.
query().from(rootOfStage(loginDialog))
       .select(bySelector(".button"))
       .queryAll();
~~~

~~~java
// Example 2-b.
Node button = query().from(buttons)
                     .select(bySelector("#resetButton"))
                     .queryFirst()
                     .get();
Assert.assertFalse(button.isVisible());
~~~

~~~java
assertNodeExists(hasText("Recycle Bin"));
assertNodeExists(hasText(endsWith("FX")));
~~~

~~~java
// Example 2-c.
NodeQuery inAllWindows = query().from(rootsOfWindows(allWindows));
Function<Node, Set<Node>> allNodes = byPredicate(is(Node.class));
//NodeQuery exists = inAllWindows.select(allNodes);

verifyThat(inAllWindows.select(allNodes), any(hasText("Recycle Bin")));
verifyThat(inAllWindows.select(allNodes), any(hasText(endsWith(".txt"))));
verifyThat(inAllWindows.select(allNodes)), every(hasText(endsWith(".txt"))));
~~~

~~~java
// Example 2-d.
NodeQuery inAllWindows = query().from(rootsOfWindows(allWindows));

verifyThat(inAllWindows.select(bySelector(".choicebox")).where(hasText("foo"))), isSelected());
verifyThat(inAllWindows.select(bySelector(".choicebox")).where(isSelected())), hasText("foo"));
~~~

### Controls

~~~java
// Example 3-a.
query().from(listView)
       .selectAt(index, bySelector(".list-cell"))
       .where(isVisible())
       .queryFirst()
~~~

~~~java
// Example 3-b.
query().from(listView)
       .select(bySelector(".list-cell"))
       .queryAll()
       .size();
~~~

~~~java
// Example 3-c.
query().from(tableView)
       .selectAt(rowIndex, bySelector(".table-row-cell"))
       .selectAt(columnIndex, bySelector(".table-cell"))
       .where(isVisible())
       .queryFirst();
~~~

~~~java
// Example 3-d.
query().from(rootOfPopupControl(popupControl))
       .selectAt(colorIndex, bySelector(".color-square"))
       .where(isVisible())
       .queryFirst();
~~~

~~~java
// Example 3-e.
query().from(rootOfPopupControl(popupControl))
       .select(bySelector(".color-square"))
       .where(isColorSquareWith(Color.RED))
       .where(isVisible())
       .queryFirst();
~~~