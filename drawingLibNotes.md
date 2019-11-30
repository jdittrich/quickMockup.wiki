#General observations
* How are primary objects and UI (e.g. handles, tooltips, etc.) separated, if at all=
* How snappy is drag and drop?

#Libraries
## draw 2 d 

* Framework for diagramming applications
* Depends on jQuery and Raphael

### Extending behavior of canvas and objects

### Undo/Redo Stack
There is a command stack. All commands extend the [command class](https://github.com/freegroup/draw2d/blob/master/src/command/Command.js). For each command (e.g. [add](https://github.com/freegroup/draw2d/blob/master/src/command/CommandAdd.js#L49)) there seems to be a counter-command (e.g. [remove](https://github.com/freegroup/draw2d/blob/master/src/command/CommandAdd.js#L68). 

Note: How are the commands called?

### Event handling

## konvajs.org