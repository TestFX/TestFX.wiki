_This is a tentative roadmap for upcoming releases._

## Version 3.2

_Tested on JDK 7 and JDK 8. Supports JavaFX 2 and JavaFX 8 (with some limitation)._

Branch: [`3.2-jdk7`](https://github.com/TestFX/TestFX/tree/3.2-jdk7).

- `GuiTest` uses `Robot` components with regression tests.
- Build system with subprojects using Gradle build tool.

## Version 4.0

_Tested on JDK 8. Fully supports JavaFX 8. Drops support of JavaFX 2._

- 4.0.0-beta.1 (December 2014): Candidate API for Toolkit component.
- 4.0.0-beta.2 (January 2015): Candidate API for Robot component.
- 4.0.0-beta.3 (January 2015): Candidate API for Matcher component.

Branch: [`master`](https://github.com/TestFX/TestFX/tree/master) or [`4.0-jdk8`](https://github.com/TestFX/TestFX/tree/4.0-jdk8).

- [x] Overhaul `Robot`s. Support headless testing with Monocle.
- [x] Overhaul of `Application` and `Stage` initialization process and remove `GuiTest`.
- [ ] Overhaul of `verifyThat` and `Matcher`s to support custom `Node`s such as ControlFX's.
- [ ] Integrates CDI (Contexts and Dependency Injection, [JSR 346](https://jcp.org/en/jsr/detail?id=346)).
- [ ] Official support for characteristics of JUnit, TestNG, Spock and Cucumber.
- [ ] Documentation for setup with IntelliJ, Eclipse and Netbeans using Maven or Gradle. Provide project stubs.
- [ ] Documentation for setup with Travis CI, Jenkins and TeamCity.
