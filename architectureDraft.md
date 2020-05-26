## Node
Description: Abstract class implementing basic methods for anything that can be displayed, dragged…

* onClick
* onDrag
* on[Event]
* draw
* destroy

### DocumentElement

![image of a wireframe button](https://user-images.githubusercontent.com/3416487/82900265-8aa38000-9f5c-11ea-8498-022f6f3b6dd9.png)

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
![image of control handles](https://user-images.githubusercontent.com/3416487/82900321-a27b0400-9f5c-11ea-8889-a3e32a6c2a4e.png)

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

![undo redo buttons](https://user-images.githubusercontent.com/3416487/82900427-cc342b00-9f5c-11ea-8d69-d73be23cca43.png)

## Command Stack
Description: Stack with commands for undo/redo

## Command
Description: For creating editing commands like moveElement, changeElementData…
Properties: 
* Name
methods:
* undo
* do

# Notes:
* Instead of relying on inheritance, we could also try to use traits – there are several combinations of behaviors like "needs to have and render children Elements" (for canvas and at least some DocumentElements), "needs to change data based on drag events" (DocumentElements, ControlElements)…
* The management of children element for Canvas and DocumentElements can be fairly simple as there should be no deep hierarchies and whatnot. Simply Redrawing everything on call of a canvas.redraw() should be no problem and adding caching should also be easy, since child elements are not influenced by their parents (except that they, scene-graph-y  are moved with their parents