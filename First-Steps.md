> [Wiki](Home) ▸ [[Documentation]] ▸ **First Steps**

## Goals

- Provide TestFX classes in a JavaFX project.
- Write a simple JavaFX application class.
- Write a simple TestFX application test class.

## Project Integration

### Artifacts

TestFX consists of modules (see next section) which are published in form of artifact files. These artifacts have a distinguished identifier (i.e. a group, name and version), and can be used by a project.

~~~
              Gradle ─┐  ┌─ Maven    Central ─┐  ┌─ jCenter    jar ─┐  ┌─ sources
                      │  │                    │  │                  │  │
╔═════════╗      ╔══════════════╗      ╔═════════════════╗      ╔══════════╗
║ Project ║╌╌╌╌╌╌║ Build system ║╌╌╌╌╌╌║ Artifact hoster ║╌╌╌╌╌╌║ Artifact ║
╚═════════╝      ╚══════════════╝      ╚═════════════════╝      ╚══════════╝
                      │  │                    │  │                     │    
                 Ant ─┘  └─ IDE      Bintray ─┘  └─ GitHub             └─ javadoc
~~~
> Figure 1: General overview of a project that uses artifacts.

- **Project:** A new or existing project.
- **Build system:** The build system used by the project. The Java compiler gathers information which artifact files are used from it.
- **Artifact hoster:** Hosts the artifact files which can be automatically (e.g. via Gradle or Maven) or manually downloaded. TestFX is deployed to Sonatype's Maven Central, Bintray, Bintray's jCenter, and to the GitHub release page of the project.
- **Artifact:** The classes for the Java compile process are provided in `jar` artifact files. Additionally for TestFX a `sources.jar` and `javadoc.jar` is provided (e.g. to use it in an IDE). 

### Modules

TestFX is organized in modules, that consist of a core module and several other modules that provide additional functionality.

~~~groovy
          ┌─ provides org.testfx.api, org.testfx.matcher, ... for the test source set.
          │                    │  │                  │  │
testCompile(group: "org.testfx", name: "testfx-core", version: "4.1.0-beta")
testCompile(group: "org.testfx", name: "testfx-junit", version: "4.1.0-beta")
          │                    │  │                     │    
          └─ provides org.testfx.framework.junit for the test source set.
~~~
> Figure 2: Excerpt build file for Gradle (`build.gradle`)

The **core module** `testfx-core` is mandatory. It contains public API classes under the package `org.testfx.api` which cover all essentials needed to test JavaFX. The core module itself depends on the Hamcrest API and Google Guava artifacts.

**Framework modules** provide support classes to test JavaFX using a specific test runner and framework. The module `testfx-junit`, for instance, provides support for JUnit under the package `org.testfx.framework.junit`. This module itself also depends on the JUnit artifact.

## Simple JavaFX application



~~~java
public class ClickApplication extends Application {
    // main entry point.
    public static void main(String[] args) {
        Application.launch(ClickApplication.class);
    }

    // application life-cycle.
    @Override public void start(Stage stage) {
        Parent sceneRoot = new ClickPane();
        Scene scene = new Scene(sceneRoot, 100, 100);
        stage.setScene(scene);
        stage.show();
    }

    // scene object.
    public static class ClickPane extends StackPane {
        public ClickPane() {
            super();
            Button button = new Button("click me!");
            button.setOnAction(actionEvent -> button.setText("clicked!"));
            getChildren().add(button);
        }
    }
}
~~~


- user interface hierarchy (spatial)
- code structure (spatial)
- process (temporal)

## Simple TestFX application test

~~~java
// entry point.
@RunWith(JUnit4.class)
public class ApplicationTestTest extends ApplicationTest {

    // application lifecycle.
    @Override
    public void start(Stage stage) {
        stage.setScene(new Scene(new ClickApplication.ClickPane(), 100, 100));
        stage.show();
        new ClickApplication().start(stage);
    }

//    @Override
//    public void start(Stage stage) {
//        Button button = new Button("click me!");
//        button.setOnAction(actionEvent -> button.setText("clicked!"));
//        stage.setScene(new Scene(new StackPane(button), 100, 100));
//        stage.show();
//    }

    // test methods.
    @Test
    public void should_contain_button() {
        // expect:
        verifyThat(".button", hasText("click me!"));
    }

    @Test
    public void should_click_on_button() {
        // when:
        clickOn(".button");

        // then:
        verifyThat(".button", hasText("clicked!"));
    }

}
~~~

- transformation (metamorphosis)
