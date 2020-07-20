# General observations
* How are primary objects and UI (e.g. handles, tooltips, etc.) separated, if at all?
* How snappy is drag and drop?

# Libraries

There seem to be several genres of libraries

1. Libraries that focus diagramming applications (draw2d, mxgraph): They bring along almost all parts needed but they can be a bit tricky if you go against their prescribed way (after all, they are for diagramming). So e.g. nesting elements can be a bit cumbersome. 
2. Interactive Drawing Libraries (konva.js, paper.js): They bring a lot of well working primitives for working with shapes, interactions and animations. The downside is that, if HTML would do fine (particularly for text rendering or defining components!), they do need to reimplement everything since they draw on canvas. 
3. general purpose MVVMs (vue.js, react): Bring along rather few helps for drag based interactivity. So all the questions of who-drags-what and mapping mouse input and element positions based on pan and zoom need to be done manually.  Work with HTML, so all that works there can be used. 

## vue.js

* General purpose MVVM, no special purpose 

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


