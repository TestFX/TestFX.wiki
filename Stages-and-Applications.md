> [Wiki](Home) ▸ [[Documentation]] ▸ **Stages and Applications**

_In [“Getting Started”](Getting-Started) we discovered how to add TestFX to an existing project and select one of the support modules for testing frameworks. You can refer to this page, if you want to know more about the core and support modules, testing frameworks, and build tools._

_On this page we will see how to setup your `Application` or individual `Stage`s and use them in tests._



~~~java
public class EmptyApplication extends Application {
    public EmptyApplication() {}

    public void init() {}

    public void start(Stage primaryStage) {
        primaryStage.show();
        Platform.exit(); 
    }

    public void stop() {}
}
~~~

~~~java
public class ClickApplication extends Application {
    public void start(Stage primaryStage) { 
        Button button = new Button("click me!");
        button.setOnAction(actionEvent -> button.setText("clicked!"));
        primaryStage.setScene(new Scene(new StackPane(button), 160, 80));
        primaryStage.show();
    }
}
~~~