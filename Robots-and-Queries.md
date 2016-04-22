> [Wiki](Home) ▸ [[Documentation]] ▸ **Robots and Queries**

_On the [previous page](Applications-and-Stages) we discovered how to let the test runner launch applications and setup stages with nodes. You can refer to it, if you want to know more about test runners, applications, stages and nodes._

<!-- This paragraph describes the objective of this page and acts as a "unit test". First expand this paragraph and then improve the content of the page to let it "pass the test". Repeat after that. -->

_On this page we will see how to query these nodes and simulate mouse and keyboard interactions on them._

~~~java
              ┌─ robot method
              │
new FxRobot().clickOn(".button");
                      │
                      └─ target query
~~~



~~~
╔══════════════╗      ╔═══════════╗      ╔═════════════╗      ╔════════════╗
║ List<Window> ║╌╌╌╌╌╌║ NodeQuery ║╌╌╌╌╌╌║ BoundsQuery ║╌╌╌╌╌╌║ PointQuery ║
╚══════════════╝      ╚═══════════╝      ╚═════════════╝      ╚════════════╝
                        │                  │                    │
                        ├─ query()         └─ query()           └─ query()
                        └─ queryAll()
~~~

~~~
interact()
interrupt()
sleep()
press(MouseButton)
release(MouseButton)
scroll()

moveTo(target), moveBy(target)
clickOn(target), rightClickOn(target), doubleClickOn(target)
drag(target), dropTo(target), dropBy(target)

press(KeyCode)
release(KeyCode)

push()
type()
write()
~~~

Underlying implementations: ....
Convenience implementation: ApplicationTest
~~~
window(target)
lookup(target).query(), queryAll()
bounds(target).query()
point(target).query()
~~~

## Robots

> **Definition:** A robot is a collection of robot methods for a certain class of user interactions.

There are different types of robots:

TODO: "waitUntil()"

- Basic interaction and timing robots: `interact()`, `interrupt()`, `sleep()`, `waitUntil()`.
- Keyboard interaction robots: `press()`, `release()`, `push()`, `type()`, `write()`.
- Mouse interaction robots: `press()`, `release()`, `scroll()`,
- Mouse interaction robots that involve movement: `moveTo()`, `clickOn()`, `drag()` `dropTo()`.

## Queries

There are different types of queries: `point()`, `bounds()`, `offset()`, `lookup()`, `window()`, `snapshot()`.

### `point()`

~~~java
point(target)
~~~

~~~java
point("Submit")                         // using a text query.
point(".button")                        // using a CSS class query.
point("#submitButton")                  // using a CSS id query.
point(lookup(queryString))              // using a node query.
~~~

~~~java
point(100, 200)                         // using screen coordinates.
point(new Point2D(100, 200))            // using a screen position.
point(new BoundingBox(0, 0, 200, 400))  // using a screen area.
point(point(100, 200))                  // using a screen position query.
point(bounds(0, 0, 200, 400))           // using a screen area query.
~~~

## Mouse Robots

### `moveTo()`

The `moveTo()` interaction moves the mouse cursor to a certain node (using a object reference, by a query, or by a predicate) or position (on screen, within a scene, or relative to a node).

~~~java
moveTo(target)
~~~

### `clickOn()`

The `clickOn()`, `doubleClickOn()`, and `rightClickOn()` mouse interactions move the mouse cursor to a certain position and uses a buttons to click.

~~~java
clickOn(target)
doubleClickOn(target)
rightClickOn(target)
~~~

~~~java
clickOn(target, MouseButton.RIGHT)
clickOn(target).clickOn(target)
~~~

~~~java
press(MouseButton.LEFT)
release(MouseButton.LEFT)
~~~

## Keyboard Robots



