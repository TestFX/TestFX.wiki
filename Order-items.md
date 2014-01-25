In this example, we want to test an order control.

![Order control](https://raw.github.com/wiki/SmartBear/TestFX/startView.png)

## Setup
As usual, we start by extending `GuiTest`:
```java
public class OrderTest extends GuiTest {
   public Parent getRootNode() {
      return new OrderControl();
   }
}
```

## Test that we can add items
Let's test that we can add items to the table by double-clicking them:
```java
public class OrderTest extends GuiTest {
   public Parent getRootNode() {
      return new OrderControl();
   }

   @Test
   public void canAddItem_byDoubleClicking() {
      doubleClick("Phones").doubleClick("Google").doubleClick("Nexus 5");
      verifyThat(".table-view", containsCell("Google Nexus 5"));
   }
}
```
![Nexus added](https://raw.github.com/wiki/SmartBear/TestFX/nexusAdded.png)

That was easy! Our control also supports adding items using drag-n-drop. We can test that like this:
```java
   @Test
   public void canAddItem_byDragNDrop() {
      doubleClick("Phones").doubleClick("Google");
      drag("Nexus 5").to(".table-view");
      verifyThat(".table-view", containsCell("Google Nexus 5"));
   }
}
```

## More tests
Here a some more tests:
```java
   @Test
   public void orderButtonIsDisabled_whenNoItemsAdded() {
      verifyThat("Order", is(disabled()));
   }
}
```
