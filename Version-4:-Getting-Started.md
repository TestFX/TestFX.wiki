*This wiki page is work-in-progress. It will be updated as the API for TestFX 4.0 evolves. Old parts of the API are generally recognized by the `org.loadui.testfx` package and will be gradually replaced by a newer API in `org.testfx`.*

## The Test Fixture

~~~java
public class LoginApplication extends Application {
    public static void main(String[] args) {
        launch(LoginApplication.class, args);
    }

    public void start(Stage stage) throws Exception {
        // ...
        stage.show();
    }
}
~~~

## The Test Skeleton

~~~java
public class LoginApplicationTest {
    // FIXTURE FIELDS.
    // FIXTURE METHODS.
    // FEATURE METHODS.
    // HELPER METHODS.
}
~~~

~~~java
public class LoginApplicationTest {
    // FIXTURE METHODS.

    @BeforeClass
    public static void setupSpec() throws Exception {
        Stage primaryStage = registerPrimaryStage();
        setupStage(stage -> stage.show());
    }

    @Before
    public void setup() throws Exception {
        setupApplication(LoginApplication.class);
    }
}
~~~

----

~~~java
@Test
public void should_login_with_correct_credentials() {
    // when:
    fx.clickOn("#usernameField").write("scott");
    fx.clickOn("#passwordField").write("tiger");
    fx.clickOn("#loginButton");

    // then:
    verifyThat("#messageLabel", containsText("User logged in!"));
}


~~~

## Addendum: Full Source Code

`src/test/java/org/testfx/demo/LoginApplication.java`:

~~~java
package org.testfx.demo;

import java.net.URL;
import javafx.application.Application;
import javafx.fxml.FXML;
import javafx.fxml.FXMLLoader;
import javafx.scene.Parent;
import javafx.scene.Scene;
import javafx.scene.control.Button;
import javafx.scene.control.Label;
import javafx.scene.control.PasswordField;
import javafx.scene.control.TextField;
import javafx.stage.Stage;

public class LoginApplication extends Application {

    public static void main(String[] args) {
        launch(LoginApplication.class, args);
    }

    @FXML TextField usernameField;
    @FXML PasswordField passwordField;
    @FXML Label messageLabel;
    @FXML Button loginButton;
    @FXML Button logoutButton;

    public void start(Stage stage) throws Exception {
        URL resource = getClass().getResource("loginForm.fxml");
        Parent parent = FXMLLoader.<Parent>load(resource);
        stage.setTitle("Login Form");
        stage.setScene(new Scene(parent));
        stage.show();
    }

}
~~~

`src/test/resources/org/testfx/demo/loginForm.fxml`:

~~~xml
<?xml version="1.0" encoding="UTF-8"?>

<?import javafx.geometry.*?>
<?import java.lang.*?>
<?import javafx.scene.control.*?>
<?import javafx.scene.layout.*?>


<StackPane prefWidth="400.0" xmlns="http://javafx.com/javafx/8" xmlns:fx="http://javafx.com/fxml/1">
   <children>
      <GridPane hgap="15.0" minHeight="-Infinity" vgap="15.0">
         <children>
            <Label minWidth="-Infinity" text="Username" GridPane.columnIndex="0" GridPane.rowIndex="0" />
            <Label minWidth="-Infinity" text="Password" GridPane.columnIndex="0" GridPane.rowIndex="1" />
            <TextField fx:id="usernameField" GridPane.columnIndex="1" GridPane.rowIndex="0" />
            <PasswordField fx:id="passwordField" GridPane.columnIndex="1" GridPane.rowIndex="1" />
            <HBox alignment="BASELINE_LEFT" spacing="15.0" GridPane.columnIndex="1" GridPane.rowIndex="2">
               <children>
                  <Label fx:id="messageLabel" text="Not logged in." />
                  <Region HBox.hgrow="ALWAYS" />
                  <Button fx:id="loginButton" defaultButton="true" text="Login" />
                  <Button fx:id="logoutButton" disable="true" text="Logout" />
               </children>
            </HBox>
         </children>
         <columnConstraints>
            <ColumnConstraints hgrow="NEVER" minWidth="10.0" />
            <ColumnConstraints hgrow="ALWAYS" minWidth="10.0" />
         </columnConstraints>
         <rowConstraints>
            <RowConstraints minHeight="10.0" vgrow="NEVER" />
            <RowConstraints minHeight="10.0" vgrow="NEVER" />
            <RowConstraints minHeight="10.0" vgrow="NEVER" />
         </rowConstraints>
      </GridPane>
   </children>
   <padding>
      <Insets bottom="20.0" left="20.0" right="20.0" top="20.0" />
   </padding>
</StackPane>
~~~







