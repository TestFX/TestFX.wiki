## Signature

```java
         ┌─ assertion method   ┌─ node matcher
         │                     │
FxAssert.verifyThat(".button", hasText("clicked!"));
                    │
                    └─ target query
```

## Assertions
Asserting in TestFX supports Hamcrest Matchers as well as Lambda expressions (requires Java 8+). Matchers for many of the JavaFX Nodes and Controls are bundled with TestFX. See, for example, `ButtonMatchers`, `ComboBoxMatchers`, `TableViewMatchers`, `NodeMatchers`, etc.

| Example                                             | Description                               |
| ----------------------------------------------------|:----------------------------------------- |
| `FxAssert.verifyThat(myNode, Matchers.contains("#back-button" ))` | Hamcrest `org.hamcrest.Matchers` |
| `FxAssert.verifyThat("Age Table", TableViewMatchers.containsRow("[alice, 30]"))` | TestFX `org.testfx.matcher.control.TableViewMatchers` |
| `FxAssert.verifyThat(".dialog .button", (Button b) -> b.isDefaultButton())` |  Lambda expression         |

The method `verifyThat` is identical to JUnit's `assertThat`, except that `verifyThat` documents a failed test with a screenshot.

### Full Examples
More examples of assertion usage can be found in this issue: [#57](https://github.com/TestFX/TestFX/issues/57)
