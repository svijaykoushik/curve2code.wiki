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

An enum of type `Object` representing the different operational modes. The available operational modes are
* kAdding - current mode is add point mode.
* kSelecting - current mode is select point mode.
* kDragging - current mode is move point mode.
* kRemoving - current mode is remove point mode.

#### gState

TBA