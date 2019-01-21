Welcome to the developer documentation.

## Global Properties

* gCanvas
* gCtx
* gBackCanvas
* gBackCtx
* gBezierPath
* Mode
* gState
* gBackgroundImg
* WIDTH
* HEIGHT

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
* kAdding - current mode is add point mode.
* kSelecting - current mode is select point mode.
* kDragging - current mode is move point mode.
* kRemoving - current mode is remove point mode.

#### gState: _[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)_

Represents current operation mode in global context. Takes a mode from the enum [Mode](#Mode) as the value.

#### gBackgroundImg: _[Element](https://developer.mozilla.org/en-US/docs/Web/API/Element)_

Represents and `<img>` element that holds the user specified image. This image is then rendered on the canvas as the background.

#### WIDTH: _[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)_

The width of the primary canvas in global context.

#### HEIGHT: _[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)_

The height of the primary canvas in global context.

## Global Methods

* Window onload event handler
* handleDown
* handleUp
* handleDownAdd
* handleDownSelect
* handleDownRemove
* updateSelected
* render

#### Window.onload handler

The starting point of the entire app. It initializes all the necessary properties and subscribes to necessary events.

#### handleDown()

Event Handler for [mousedown](https://developer.mozilla.org/en-US/docs/Web/Events/mousedown) event. Based on the current mode, It performs the corresponding operation on mouse down.

TBA
