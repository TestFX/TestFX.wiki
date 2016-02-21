> [Wiki](Home) ▸ [[Documentation]] ▸ **Robots and Queries**

_On the [previous page](Applications-and-Stages) we discovered how to let the test runner launch applications and setup stages with nodes. You can refer to it, if you want to know more about test runners, applications, stages and nodes._

<!-- This paragraph describes the objective of this page and acts as a "unit test". First expand this paragraph and then improve the content of the page to let it "pass the test". Repeat after that. -->

_On this page we will see how to query these nodes and simulate mouse and keyboard interactions on them._

## Robots

> **Definition:** A robot is a collection of robot methods for a certain class of user interactions.

There are different types of robots: 

- Basic interaction and timing robots: `interact()`, `interrupt()`, `sleep()`, `waitUntil()`.
- Keyboard interaction robots: `press()`, `release()`, `push()`, `type()`, `write()`.
- Mouse interaction robots: `press()`, `release()`, `scroll()`, 
- Mouse interaction robots that involve movement: `moveTo()`, `clickOn()`, `drag()` `dropTo()`.

## Queries

There are different types of queries: `point()`, `bounds()`, `offset()`, `lookup()`, `window()`, `snapshot()`.

### `point()`

## Mouse Robots

### `moveTo()`

The `moveTo()` interaction moves the mouse cursor to a certain node (using a object reference, by a query, or by a predicate) or position (on screen, within a scene, or relative to a node).

~~~java
moveTo("Submit")                 // using a text query (String).
moveTo(".button")                // using a CSS class query (String).
moveTo("#submitButton")          // using a CSS id query (String).
~~~

~~~java
moveTo(100.0, 200.0)             // using screen coordinates (double, double).
moveTo(point(100, 200))          // using a screen position (Point2D).
moveTo(bounds(0, 0, 200, 400))   // using a screen area (Bounds).
moveTo(offset(ref, 50, 100))     // using a offset (Object, double, double).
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
