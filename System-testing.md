https://github.com/SmartBear/loadui/tree/master/loadui-fx-integration-tests/src/test/java/com/eviware/loadui/test/ui/fx

https://github.com/SmartBear/loadui/tree/master/loadui-fx-integration-tests/src/main/java/com/eviware/loadui/test/ui/fx/states

https://github.com/SmartBear/loadui/blob/master/loadui-integration-tests/src/main/java/com/eviware/loadui/test/TestState.java

```java
public class ApplicationStarted extends TestState
{
    @Override
    protected TestState parentState()
    {
        return TestState.ROOT;
    }

    @Override
    protected void enterFromParent()
    {
        MyApplication.main(null); //Start the application
    }

    @Override
    protected void exitToParent()
    {
    }
}
```