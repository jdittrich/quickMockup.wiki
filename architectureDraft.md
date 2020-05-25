## Node
Description: Abstract class implementing basic methods for anything that can be displayed, dragged…

* onClick
* onDrag
* on[Event]
* draw
* destroy

### DocumentElement

Description: Content of the document (in contrast to a handle, which is not content itself). 

Extends: Node

Properties: 
* Children (Collection of DocumentElements)
* Data (JSON)
* Template (String)
* xPos (Number)
* yPos (Number)
* width (Number)
* height (Number)
* Canvas (Canvas)

### ControlElement
Description: _An element that is not content, but is rather used to change data or to highlight something_ 
Extends: Node

## Canvas

Description: _Container element on which the other elements are drawn. Also holds selection and other central objects._

Extends: Node?

Properties:
* Selection (Collection of DocumentElements)
* Children (Collection of DocumentElements)
* Zoom (Number)

# Commands

## Command Stack
Description: Stack with commands for undo/redo

## Command
Description: For creating editing commands like moveElement, changeElementData…
Properties: 
* Name
methods:
* undo
* do