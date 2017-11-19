_This is a tentative roadmap for upcoming releases._

## Version 4.0

_Tested on JDK 8. Fully supports JavaFX 8. Drops support of JavaFX 2._

- [x] Overhaul `Robot`s. Support headless testing with Monocle.
- [x] Overhaul of `Application` and `Stage` initialization process and remove `GuiTest`.
- [ ] Overhaul of `verifyThat` and `Matcher`s to support custom `Node`s such as ControlFX's.
- [ ] Integrates CDI (Contexts and Dependency Injection, [JSR 346](https://jcp.org/en/jsr/detail?id=346)).
- [ ] Official support for characteristics of JUnit, TestNG, Spock and Cucumber.
- [ ] Documentation for setup with IntelliJ, Eclipse and Netbeans using Maven or Gradle. Provide project stubs.
- [ ] Documentation for setup with Travis CI, Jenkins and TeamCity.
