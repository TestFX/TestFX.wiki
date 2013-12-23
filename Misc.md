### Finding Nodes
TestFX can find nodes for you. The method `findAll` will return an `Set<Node>` and `find` will return the first match. They both accept the following types of arguments:

| Example                                            | Description                      |
| -------------                                      |:---------------------------------|
| `Node cancelButton = find( "Cancel" )`             | Text of a Labeled node.     |
  `Node n = find( ".tool-box #expander" )`           | CSS selector.             | 
  `ListView l = find( (ListView l) -> l.getItems().size() > 5 )` | Lambda expression.  |
  `Set<Node> yellowNodes = findAll( isYellow )` | Node that conforms to a [Matcher](Matchers).  |
