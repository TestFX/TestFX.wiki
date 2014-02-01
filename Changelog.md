### New in 3.1.2: ###
 * Now releases SHIFT, CTRL, ALT keys and mouse buttons on test fail.
 * User can now abort test by moving the mouse cursor manually.
 * No longer fixed scene size (you can test large nodes).
 * Improved error message for `hasText` matcher.
 * Now times out if the FX thread is not responding in 5 seconds.
 * Improved node searching.
 * Added `pushNoWait` and `releaseNoWait`.
 * Fixed `TextInputControl.clear` implementation. No runs in FX thread.

### New in 3.1.0: ###
 * New functionality:
  * [Support for following _labelFor_ references](https://github.com/SmartBear/TestFX/wiki/Login-form#using-textlabels), using `Commons.nodeLabeledBy`.
  * #31: [Support for clearing TextFields and TextAreas](https://github.com/SmartBear/TestFX/blob/master/src/test/java/org/loadui/testfx/TextInputControlsTest.java).
 * Fixes:
  * #33: Fixed [odd drag-n-drop bug](https://github.com/SmartBear/TestFX/issues/33).
  * #36: [Double clicking with secondary mouse button now works](https://github.com/SmartBear/TestFX/issues/36).
  * #37: [Fixed generics (fewer warnings in code using TestFX)](https://github.com/SmartBear/TestFX/pull/37).

### New in 3.0.0: ###
 * JavaFX 8 support.
 * Never clicks invisible nodes.
 * Never clicks nodes outside of scene.
 * Can now click nodes that are mostly outside of a scene.
 * TableView support.
 * ListView support.
 * No need to fork JVM between tests (no custom POM needed).
 * API change. Now implement `getRootNode()` instead of calling `showNodeInStage()`.
 * Package restructuring.