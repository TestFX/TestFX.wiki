Some TestFX methods accepts a Hamcrest [Matchers](http://hamcrest.org/JavaHamcrest/javadoc/1.3/org/hamcrest/Matchers.html). A few JavaFX-specific matchers are bundled with TestFX; these are:

| Example                                             | Description                               |
| ----------------------------------------------------|:----------------------------------------- |
| `hasLabel( String )` |          |
| `hasLabel( Matcher<String> )` | Any [`org.hamcrest.Matcher<String>`](http://hamcrest.org/JavaHamcrest/javadoc/1.3/org/hamcrest/Matchers.html)       |