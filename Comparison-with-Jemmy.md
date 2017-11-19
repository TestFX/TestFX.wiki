In this comparison we are using the [sample project][1] from the Jemmy website.

### Jemmy example
```java
@Test
public void hello() {
    //first find the scene. As there is only one scene, no need to provide 
    //any lookup criteria
    SceneDock scene = new SceneDock();

    //next find a list within the scene
    ListViewDock list = new ListViewDock(scene.asParent());

    //save original location for the purpose of returning back
    //there is only one text filed
    final TextInputControlDock address = new TextInputControlDock(scene.asParent());
    String location = address.getText();

    //go to the end of the location line and add "/test_data/folder1" 
    //Hit enter afterwards
    address.asSelectionText().to(address.getText().length());
    address.type("testdata");
    address.keyboard().pushKey(ENTER);

    //there is supposed to be the "folder1" subdir which, in turn,
    //contains a file
    new ListItemDock(list.asList(), new LookupCriteria() {

        @Override
        public boolean check(Object cntrl) {
            return cntrl.toString().endsWith("folder1");
        }
    }).mouse().click(2);

    //now let's get back to JavaFX project, where we started by selecting
    //"JavaFX" in the ChoiseBox
    new ComboBoxDock(scene.asParent()).asSelectable().selector().
            select(new File(location));

    //make sure we got back by checking the location field
    address.wrap().waitProperty(Wrap.TEXT_PROP_NAME, location);

    //go back to "explorer" folder. Find the button by id, for a change
    new LabeledDock(scene.asParent(), "back_btn").mouse().click();

    //select the test itself
    new ListItemDock(list.asList(), "file.txt", SUBSTRING).mouse().click(1);
}
```

### TestFX example
```java
import static javafx.scene.input.KeyCode.ENTER;

@Test
public void hello() {
    clickOn("#address-field").type("testdata").push(ENTER);
    doubleClickOn("folder1");
    clickOn(".combo-box").clickOn("Tests");
    clickOn("#back_btn").clickOn("file.txt");
}
```

[1]: https://jemmy.java.net/JemmyFXGuide/jemmy-guide.html#sample "Jemmy sample project"