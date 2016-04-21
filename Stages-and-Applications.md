> [Wiki](Home) ▸ [[Documentation]] ▸ **Stages and Applications**

_In [“First Steps”](First-Steps) we discovered how to add TestFX to an existing project and select one of the support modules for testing frameworks. You can refer to this page, if you want to know more about the core and support modules, testing frameworks, and build tools._

_On this page we will see how to setup your `Application` or individual `Stage`s and use them in tests._




~~~java
          ┌─ primary stage
          │
FxToolkit.registerPrimaryStage();
FxToolkit.setupApplication(ClickApplication.class);
                           │
                           └─ application
~~~

~~~
FxToolkit.setupApplication(FooApplication)
FxToolkit.setupStage()
FxToolkit.setupScene()
FxToolkit.setupSceneRoot()
FxToolkit.setupSceneObject()
~~~


Underlying implementations: `ToolkitService`, `ToolkitServiceImpl`.
Convenience implementation: inheritance `ApplicationTest`, composition `ApplicationRule`.
