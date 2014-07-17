_This is a tentative roadmap for upcoming releases._

## Version 3.2

_Supports JavaFX 2 and JavaFX 8 (with some limitation)._

- `GuiTest` uses `Robot` components with regression tests.
- Build system with subprojects using Gradle build tool.

## Version 4.0

_Fully supports JavaFX 8. Drops support of JavaFX 2._

- Overhaul `Robot`s.
- Overhaul of `Application` and `Stage` initialization process and remove `GuiTest`.
- Overhaul of `verifyThat` and `Matcher`s.
- Integrates CDI (Contexts and Dependency Injection, [JSR 346](https://jcp.org/en/jsr/detail?id=346)).

