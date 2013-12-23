| Example                         | Description                      |
| --------------------------------|:---------------------------------|
| `sleep(5, SECONDS)`     | [TimeUnit](http://docs.oracle.com/javase/7/docs/api/java/util/concurrent/TimeUnit.html)                   |
  `waitUntil("Task completed!")`  | Node Label or CSS selector      | 
  `waitUntil(statusBar, hasText("Idle"))` | waitUntil(Node, [Matcher](Matchers))         | 
  `waitUntil("#ok-button", is( visible() )` | waitUntil(String, [Matcher](Matchers))         |
  `waitUntil(numberOf(".player"), is( 3 )` | waitUntil(Callable, [Matcher](Matchers))         |
  `waitUntil(myTextField, (TextField t) -> !t.isDisabled()` | waitUntil(Node, Predicate)         |

The `waitUntil` methods have an optional third timeout argument.