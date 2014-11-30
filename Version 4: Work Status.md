Work on TestFX 4.0 is based on different components as explained here. The table below gives an overview and 
will be updated.

**Status legend:** `1-Alpha` (in prototype phase), `2-Beta` (in testing phase), `3-Candidate` (in review phase), `4-Stable` (production ready).

## Core Components

| Component       | Status        | Description |
|:--------------- |:------------- |:----------- |
| API             | (see other components) | `org.testfx.api`: Primary API for UI tests and static contexts. |
| Lifecycle       | `2-Beta`      | `org.testfx.lifecycle`: Setup and cleanup of UI components. |
| Robot           | `3-Candidate` | `org.testfx.robot`: Simulation of UI interaction with mouse and keyboard. |
| Assertion       | `1-Alpha`     | `org.testfx.assert`: Verification of the state of UI components. |
| Matcher         | `1-Alpha`     | `org.testfx.matcher`: Hamcrest matchers for UI components. |
| Service         | `2-Beta`      | `org.testfx.service`: Lookup of UI components, location of points and bounds. |
| [Util]          | `2-Beta`      | `org.testfx.util`: Utilities. |

[Util]: https://github.com/TestFX/TestFX/pull/154

## Module Components

| Component        | Status        | Description |
|:---------------- |:------------- |:----------- |
| Framework/JUnit4 | `1-Alpha`     | `org.testfx.framework.junit`: Integration to JUnit 4 test framework. |
| Framework/TestNG | `1-Alpha`     | `org.testfx.framework.testng`: Integration to TestNG test framework. |
| Framework/Spock  | `1-Alpha`     | `org.testfx.framework.spock`: Integration to Spock test framework. |
| Matcher/JavaFX8  | `1-Alpha`     | Matchers for JavaFX 8 components. |
| Matcher/ControlsFX | `1-Alpha`   | Matchers for ControlsFX components. |
| Injection/Guice  | `1-Alpha`     | `org.testfx.injection.guice`: Injection with Google Guice. |
| Injection/Weld   | `1-Alpha`     | `org.testfx.injection.weld`: Injection with JBoss Weld CDI (JSR 346: Contexts and Dependency Injection). |
