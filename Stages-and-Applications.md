> [Wiki](Home) ▸ [[Documentation]] ▸ **Stages and Applications**

_In [“First Steps”](First-Steps) we discovered how to add TestFX to an existing project and select one of the support modules for testing frameworks. You can refer to this page, if you want to know more about the core and support modules, testing frameworks, and build tools._

_On this page we will see how to setup your `Application` or individual `Stage`s and use them in tests._


- Public API: `FxToolkit`.
- Internal API: `ToolkitService`, `ToolkitServiceImpl`.
- Test Runner: inheritance `ApplicationTest`, composition `ApplicationRule`.

~~~java
          ┌─ primary stage
          │
FxToolkit.registerPrimaryStage();
FxToolkit.setupApplication(ClickApplication.class);
                           │
                           └─ application
~~~

~~~
FxToolkit.setupApplication(ClickApplication.class);
FxToolkit.setupApplication(() -> new ClickApplication());
FxToolkit.cleanupApplication(clickApplication);

FxToolkit.setupStage(stage -> stage.setScene(...));
FxToolkit.setupScene(() -> new Scene(...));
FxToolkit.setupSceneRoot(() -> new ClickApplication.ClickPane());
FxToolkit.setupSceneObject(() -> new Button(...));

FxToolkit.showStage();
FxToolkit.hideStage();
FxToolkit.cleanupStages();
~~~



## Discussion.

### General approach for integration and unit testing

~~~java
public class ClickApplicationTest {
    public static void main(String[] args) throws Exception {
        FxToolkit.registerPrimaryStage();
        FxToolkit.setupApplication(ClickApplication.class);
    }
}
~~~

~~~java
public class ClickApplicationTest {
    @Before public void setup() throws Exception {
        FxToolkit.registerPrimaryStage();
        FxToolkit.setupApplication(ClickApplication.class);
    }

    @After public void cleanup() {}

    @Test public void test_one() {}
    @Test public void test_two() {}
}
~~~

### Class inheritance approach
~~~java
public class ClickApplicationTest extends ApplicationTest {
    @Override public void start(Stage stage) throws Exception {
        new ClickApplication().start(stage);
    }

    @Override public void stop() {}

    @Test public void test_one() {}
    @Test public void test_two() {}
}
~~~

### Object composition approach
~~~java
public class ClickApplicationTest {
    @Rule public ApplicationRule robot = new ApplicationRule(() -> {
        return new ClickApplication();
    });

    @Test public void test_one() {}
    @Test public void test_two() {}
}
~~~

### Advanced use-cases
