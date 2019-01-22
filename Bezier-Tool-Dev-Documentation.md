Welcome to the developer documentation.

## Global Properties

* [gCanvas](#gcanvas-element)
* [gCtx](#gctx-renderingcontext)
* [gBackCanvas](#gbackcanvas-element)
* [gBackCtx](#gbackctx-renderingcontext)
* [gBezierPath](#gbezierpath-bezierpath)
* [Mode](#mode-object)
* [gState](#gstate-object)
* [gBackgroundImg](#gbackgroundimg-element)
* [WIDTH](#width-number)
* [HEIGHT](#height-number)

#### gCanvas: _[Element](https://developer.mozilla.org/en-US/docs/Web/API/Element)_

The `<canvas>` element used for drawing paths in global context.

#### gCtx: _[RenderingContext](https://developer.mozilla.org/en-US/docs/Web/API/RenderingContext)_

The `<canvas>` element's 2D context used for drawing on the canvas in global context.

#### gBackCanvas: _[Element](https://developer.mozilla.org/en-US/docs/Web/API/Element)_

The secondary `<canvas>` element in global context.

This secondary canvas element is used to render the background image to the primary canvas.

#### gBackCtx: _[RenderingContext](https://developer.mozilla.org/en-US/docs/Web/API/RenderingContext)_

The secondary `<canvas>` element's 2D context used for drawing on the secondary canvas in global context.

#### gBezierPath: _BezierPath_

The instance of BezierPath in global context.

#### Mode: _[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)_

An enum of type `Object` representing the different operational modes in global context. The available operational modes are
* kAdding - current mode is [add points mode](https://github.com/svijaykoushik/curve2code/wiki/Bezier-Tool#add-points-mode) mode.
* kSelecting - current mode is select point mode.
* kDragging - current mode is [move points](https://github.com/svijaykoushik/curve2code/wiki/Bezier-Tool#move-points-mode) mode.
* kRemoving - current mode is [remove point](https://github.com/svijaykoushik/curve2code/wiki/Bezier-Tool#remove-points-mode) mode.

#### gState: _[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)_

Represents current operation mode in global context. Takes a mode from the enum [Mode](#Mode) as the value.

#### gBackgroundImg: _[Element](https://developer.mozilla.org/en-US/docs/Web/API/Element)_

Represents and `<img>` element that holds the user specified image. This image is then rendered on the canvas as the background.

#### WIDTH: _[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)_

The width of the primary canvas in global context.

#### HEIGHT: _[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)_

The height of the primary canvas in global context.

## Global Methods

* [Window onload event handler](#windowonload-handler)
* [handleDown](#handledownevent-event)
* [handleUp](#handleupevent-event)
* [getMousePosition](#getmousepositionevent-event-point)
* [handleDownAdd](#handledownaddpos-point)
* [handleDownSelect](#handledownselectpos-point-boolean)
* [updateSelected](#updateselectedevent-event)
* [handleDownRemove](#handledownremovepos-point)
* [render](#render)

#### Window.onload() handler

The starting point of the entire app. It initializes all the necessary properties and subscribes to necessary events.

#### handleDown(event: _[Event](https://developer.mozilla.org/en-US/docs/Web/API/Event)_)

Event Handler for [mousedown](https://developer.mozilla.org/en-US/docs/Web/Events/mousedown) event. Based on the current mode, It performs the corresponding operation on mouse down.


#### handleUp(event: _[Event](https://developer.mozilla.org/en-US/docs/Web/API/Event)_)

Event Handler for [mouseup](https://developer.mozilla.org/en-US/docs/Web/Events/mouseup) event. Clears the current selected point that has been dragged and dropped.

#### getMousePosition(event: _[Event](https://developer.mozilla.org/en-US/docs/Web/API/Event)_): _Point_

The current mouse position within the canvas.

**Parameters** event object of the current mouse event([mousedown](https://developer.mozilla.org/en-US/docs/Web/Events/mousedown) & [mouseup](https://developer.mozilla.org/en-US/docs/Web/Events/mouseup) are accepted).

**returns** The current mouse position

#### handleDownAdd(pos: _Point_)

Adds a new point at the current mouse position on the canvas. This method is called internally during the mouse down event when the current mode is [add points mode](https://github.com/svijaykoushik/curve2code/wiki/Bezier-Tool#add-points-mode).

**Parameters** _pos_ - current mouse coordinates on the canvas.

#### handleDownSelect(pos: _Point_): _[Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)_

Selects the user selected point in the current mouse position on the canvas and prepares it for moving it along the canvas. This method is called internally during the mouse down event when the current mode is [add points mode](https://github.com/svijaykoushik/curve2code/wiki/Bezier-Tool#add-points-mode) or [move points mode](https://github.com/svijaykoushik/curve2code/wiki/Bezier-Tool#move-points-mode).

**Parameters** _pos_ - current mouse coordinates on the canvas.

**returns** `true` if the current mode is [move points mode](https://github.com/svijaykoushik/curve2code/wiki/Bezier-Tool#move-points-mode) else `false`

#### updateSelected(event: _[Event](https://developer.mozilla.org/en-US/docs/Web/API/Event)_)

Event handler for [mousemove](https://developer.mozilla.org/en-US/docs/Web/Events/mousemove) event. The handler updates the current position of the point when it's being dragged along the canvas.

#### handleDownRemove(pos: _Point_)

Deletes the selected point in the current mouse position on the canvas.

**Parameters** _pos_ - current mouse coordinates on the canvas.

#### render()

* Paints the background image.
* Draws the points and a path connecting the points.
* renders the JavaScript code for the drawn path.

