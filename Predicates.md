Some TestFX methods accepts a Guava `com.google.common.base.Predicate`. You can create your own predicates or use the predefines ones. There are the predefined ones:

| Example                                             | Description                               |
| ----------------------------------------------------|:----------------------------------------- |
| `hasLabel( String )` |          |
| `hasLabel( Matcher<String> )` | Any [`org.hamcrest.Matcher<String>`](http://hamcrest.org/JavaHamcrest/javadoc/1.3/org/hamcrest/Matchers.html)       |