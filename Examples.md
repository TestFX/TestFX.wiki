Please contribute to this page by adding examples or links to examples. If you don't want or cannot edit this page, you can add your contribution as a comment to [this issue](https://github.com/SmartBear/TestFX/issues/34) (it will then be added to this page).

-----
## Login form

![Login dialog](https://raw.github.com/wiki/SmartBear/TestFX/login.png)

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

verifyNodeExists( "Welcome Steve" );
```