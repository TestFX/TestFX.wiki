## Signature

```java
         ┌─ assertion method   ┌─ node matcher
         │                     │
FxAssert.verifyThat(".button", hasText("clicked!"));
                    │
                    └─ target query
```

## Assertions
Asserting in TestFX supports Hamcrest Matchers as well as Lambda expressions (Java 8 only). Some handy Node matchers, such as `hasText(String)` are bundled with TestFX.

| Example                                             | Description                               |
| ----------------------------------------------------|:----------------------------------------- |
| `verifyThat("People Age Table", containsRowAtIndex(1, "[alice, 30]"))` | Hamcrest [Matcher](Matchers) |
| `verifyThat(myNode, contains("#back-button" ))` | Hamcrest [Matcher](Matchers) |
| `verifyThat(".dialog .button", (Button b) -> b.isDefaultButton())` |  Lambda expression         |

The method `verifyThat` is identical to JUnit's `assertThat`, except that `verifyThat` documents a failed test with a screenshot.

### Full Examples
More examples of assertion usage can be found in this issue: [#57](https://github.com/TestFX/TestFX/issues/57)
