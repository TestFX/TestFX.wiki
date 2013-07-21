## Controlling the Mouse

### Clicking 
Clicking is done using the methods `click()`, `doubleClick()` or `rightClick()`. All these methods can be used in the following ways:

| Example                          | Description                      |
| -------------                    |:---------------------------------|
| `click( "Cancel" )`              | Text of a Labeled node           |
  `click( ".tool-box #expander" )` | CSS selector                     | 
  `click( myNode )`                | Any JavaFX Node                  |
  `click( 90, 205 )`               | Click an X-Y coordinate          |  
  `click()`                        | Click at current cursor position |  

### Drag-n-drop
Drag-n-drop is done using `drag( something ).to( somethingElse )`, and supports the same arguments as `click()`. 

## Controlling the Keyboard

## Verifying


## Miscellaneous
`find()`