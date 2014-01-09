Please contribute to this page by adding examples or links to examples. If you don't want or cannot edit this page, you can add your contribution as a comment to [this issue](https://github.com/SmartBear/TestFX/issues/34) (it will then be added to this page).

-----
## Login form

![Login dialog](https://raw.github.com/wiki/SmartBear/TestFX/login.png)

```java
click("User name").type("steve");
click("Password").type("duke4ever");
click(".button:default");

verifyNodeExists( "Welcome Steve" );
```