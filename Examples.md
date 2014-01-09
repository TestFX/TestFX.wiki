Please contribute to this page by adding examples or links to examples. If you don't want or cannot edit this page, you can add your contribution as a comment to [this issue](https://github.com/SmartBear/TestFX/issues/34) (it will then be added to this page).

-----
# Login form
We want to test the login form shown below.

![Login dialog](https://raw.github.com/wiki/SmartBear/TestFX/login.png)

## Setup
We start by creating a new class that extends `GuiTest`. Since GuiTest is abstract, our IDE will prompt us to implement the abstract method `getRootNode`:
```java
public class LoginTest extends GuiTest
{
   public Node getRootNode()
   {
      //TODO
   }
}
```
`getRootNode` should return the node that we want to test. That Node will be used as the root node in a Scene that TestFX will create for us when starting the test. Let's say that the class that we want to test is called ´LoginForm´. Let's also create a test method:
```java
public class LoginTest extends GuiTest
{
   public Node getRootNode()
   {
      return new LoginForm();
   }

   @Test
   public void validCredentials_should_loginSuccessfully
   {
      //TODO
   }
}
```
## Test
We can now implement our test method in several different ways. Here are some examples (of course you can also mix and match between the various styles):

### Using text/labels
```java
click("User name").type("steve");
click("Password").type("duke4ever");
click("Login");

verifyNodeExists( "Welcome Steve" );
```

### Using the keyboard
```java
type("steve").push(TAB);
type("duke4ever");
push(ENTER);

verifyNodeExists( "Welcome Steve" );
```

### Using CSS classes
```java
click(".text-field").type("steve");
click(".password-field").type("duke4ever");
click(".button:default");

verifyNodeExists( ".dialog" );
```

### Using CSS ID's
This requres that the Nodes have ID's set.
```java
click("#user-name").type("steve");
click("#password").type("duke4ever");
click("#confirm");

verifyNodeExists( "#welcome-message" );
```