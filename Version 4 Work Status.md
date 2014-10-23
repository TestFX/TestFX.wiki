Work on TestFX 4.0 is based on different components as explained here. The table below gives an overview and 
will be updated.

**Status legend:** `1-Alpha` (in prototype phase), `2-Beta` (in testing phase), `3-Candidate` (in review phase), `4-Stable` (production ready).

## Core Components

| Component       | Status        | Description |
|:--------------- |:------------- |:----------- |
| Lifecycle       | `1-Alpha`     | Setup and cleanup of test fixtures. |
| Robots          | `3-Candidate` | UI interaction simulation for mouse and keyboard. |
| Verifier        | `1-Alpha`     | Verification of the state of UI components. |
| Matchers        | `1-Alpha`     | |
| Services        | `2-Beta`      | Lookup of UI components, Location of points and bounds. |
| Util            | `2-Beta`      | |

## Module Components

| Component       | Status        | Description |
|:--------------- |:------------- |:----------- |
| Framework       | `1-Alpha`     | Integration into test frameworks (JUnit 4, TestNG, ...). |
| Matchers<br>(JavaFX 8)  | `1-Alpha`     | |
| Matchers<br>(ControlsFX 8)  | `1-Alpha`     | |
| CDI             | `1-Alpha`     | Integration with Contexts and Dependency Injection (CDI). |
