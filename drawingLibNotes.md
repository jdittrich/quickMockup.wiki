# General observations
* How are primary objects and UI (e.g. handles, tooltips, etc.) separated, if at all?
* How snappy is drag and drop?

# Libraries
## draw 2 d 

* Framework for diagramming applications
* Depends on jQuery and Raphael

### Extending behavior of canvas and objects

* The library follows a class-ish structure. The class methods are often empty and to be overwritten by the instances. See, e.g. [command](https://github.com/freegroup/draw2d/blob/master/src/command/Command.js) which then is extended by [the instances](https://github.com/freegroup/draw2d/tree/master/src/command)

### Undo/Redo Stack
There is a command stack. All commands extend the [command class](https://github.com/freegroup/draw2d/blob/master/src/command/Command.js). For each command (e.g. [add](https://github.com/freegroup/draw2d/blob/master/src/command/CommandAdd.js#L49)) there seems to be a counter-command (e.g. [remove](https://github.com/freegroup/draw2d/blob/master/src/command/CommandAdd.js#L68). 

Note: How are the commands called?

### Event handling
* converts to canvas coordinates to get positions (see e.g. [this canvas method](https://github.com/freegroup/draw2d/blob/master/src/Canvas.js#L187))

## konvajs.org
Object Oriented API 2d canvas library implemented in type script

* Base class of [Node](https://konvajs.org/api/Konva.Node.html) from which shapes, layers and even stage inherit
    * Among other things, provides the methods for [drag and drop](https://konvajs.org/api/Konva.Node.html#startDrag__anchor), destroy, clone.
    * Container holds things, stage, layers inherit from it
    * No undo-redo included


