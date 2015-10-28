## Assertions
Asserting in TestFX supports Hamcrest Matchers as well as Lambda expressions (Java 8 only). Some handy Node matchers, such as `hasText(String)` are bundled with TestFX.

| Example                                             | Description                               |
| ----------------------------------------------------|:----------------------------------------- |
| `verifyThat( "My folder", contains( 3, ".file" ) )` | Hamcrest [Matcher](Matchers) |
| `verifyThat( myNode, contains( "#back-button" ) )` | Hamcrest [Matcher](Matchers) |
| `verifyThat( ".dialog .button", (Button b) -> b.isDefaultButton() )` |  Lambda expression         |

The method `verifyThat` is identical to JUnit's `assertThat`, except that `verifyThat` documents a failed test with a screenshot.


There is also the `assertNodeExists` method:

| Example                                             | Description                               |
| ----------------------------------------------------|:----------------------------------------- |
| `assertNodeExists( hasText( "Recycle Bin" ) )` | assertNodeExists( [Matcher](Matchers) )         |
| `assertNodeExists( hasText( endsWith("FX") ) )` | `hasLabel( Matcher<String> )`                     |

### Full Examples
More examples of assertion usage can be found in this issue: [#57](https://github.com/TestFX/TestFX/issues/57)
