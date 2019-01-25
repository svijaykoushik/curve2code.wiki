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

#### handleDownAdd(pos: _[Point](#Point)_)

Adds a new point at the current mouse position on the canvas. This method is called internally during the mouse down event when the current mode is [add points mode](https://github.com/svijaykoushik/curve2code/wiki/Bezier-Tool#add-points-mode).

**Parameters** _pos_ - current mouse coordinates on the canvas.

#### handleDownSelect(pos: _[Point](#Point)_): _[Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)_

Selects the user selected point in the current mouse position on the canvas and prepares it for moving it along the canvas. This method is called internally during the mouse down event when the current mode is [add points mode](https://github.com/svijaykoushik/curve2code/wiki/Bezier-Tool#add-points-mode) or [move points mode](https://github.com/svijaykoushik/curve2code/wiki/Bezier-Tool#move-points-mode).

**Parameters** _pos_ - current mouse coordinates on the canvas.

**returns** `true` if the current mode is [move points mode](https://github.com/svijaykoushik/curve2code/wiki/Bezier-Tool#move-points-mode) else `false`

#### updateSelected(event: _[Event](https://developer.mozilla.org/en-US/docs/Web/API/Event)_)

Event handler for [mousemove](https://developer.mozilla.org/en-US/docs/Web/Events/mousemove) event. The handler updates the current position of the point when it's being dragged along the canvas.

#### handleDownRemove(pos: _[Point](#Point)_)

Deletes the selected point in the current mouse position on the canvas.

**Parameters** _pos_ - current mouse coordinates on the canvas.

#### render()

* Paints the background image.
* Draws the points and a path connecting the points.
* renders the JavaScript code for the drawn path.

***

## Point

A 2D coordinate on the canvas

#### constructor(newX: _[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)_, newY: _[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)_)

creates an instance of Point with the supplied coordinate values

**Parameters**
* _newX_- x-coordinate of the new point on the canvas.
* _newY_- y-coordinate of the new point on the canvas.

### Private properties

#### my: _[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)_
 Self reference to the current object in scope.

#### xVal: _[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)_

x - coordinate of the point.

#### yVal: _[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)_

y - coordinate of the point.

#### RADIUS: _[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)_

Half length of the side of the square that is drawn to represent the point on the canvas/

#### SELECT_RADIUS: _[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)_

Radius of the selection area of the point. The point is selected when a [mousedown](https://developer.mozilla.org/en-US/docs/Web/Events/mousedown) event occurs within the selection radius.

### Public Methods

#### x(): _[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)_
gets the x-coordinate of the point.

**returs** the x-coordinate

#### y(): _[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)_
gets the y-coordinate of the point.

**returs** the y-coordinate

#### set(x: _[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)_, y: _[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)_)

Sets the new x & y coordinates of the point

**Parameters**
* _x_- new x-coordinate of the point on the canvas.
* _y_- new y-coordinate of the point on the canvas.

#### drawSquare(ctx: _[RenderingContext](https://developer.mozilla.org/en-US/docs/Web/API/RenderingContext)_)

draws a square to represent the point on the canvas.

**Parameters** ctx - rendering context of the canvas on which the point is to be drawn.

#### computeSlope(pt: _[Point](#Point)_): _[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)_

Computes the slope between the current point and the specified point.

**Parameters** pt - The point to which the slope is to be calculated.

**returns** the slope between the two points.

#### contains(pt: _[Point](#Point)_): _[Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)_

Check if the given point is in range of the current point.

**Parameters** pt - The point which is to be checked for range constraint.

**returns** `true` if the given point is in the range.

#### offsetFrom(pt: _[Point](#Point)_): _[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)_

Calculates the distance from the given point to the current point.

**Parameters** pt - The point from which the offset is to be calculated.

**returns** an object with the x & y offsets

#### translate(xDelta: _[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)_, yDelta: _[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)_)

Translates the current point to the given delta values

**Parameters**
* _xDelta_ - Delta value along which the point has to be translated along the x-axis.
* _yDelta_ - Delta value along which the point has to be translated along the y-axis.

***

## ControlPoint

A 2D point that represents the control point in a Bezier curve.

#### constructor(angle: _[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)_, magnitude: _[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)_, owner: _LineSegment_, isFirst: _[Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)_)

Creates a new control point to the specified owner

**Parameters**

* angle - The angle of inclination of the line joining the control point from the owner point in the path
* magnitude - the magnitude of the control point from the owner point in the path
* owner - the reference to the owner to which the control point belongs to.
* isFirst - is the control point first in a pair of control points.

### Private Properties

#### my: _[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)_
 Self reference to the current object in scope.

#### _angle: _[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)_
 
The angle of inclination for the line segment joining the control point pair.

#### _magnitude: _[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)_

The magnitude of the control point from the point in the path that owns this control point.

#### _owner: _LineSegment_

A reference to the point in the path that the control point belongs to.

#### _isFirtst: _[Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)_

Whether the control point is the first in the pair of control points that belongs to the [owner](#_owner).

### Private Methods

#### computeMagnitudeAngleFromOffset(xDelta: _[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)_, yDelta: _[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)_)

Computes the magnitude and angle of the line joining the control point pair.

**Parameters**

* xDelta - Delta value in the x - coordinate.
* yDelta - Delta value in the y - coordinate.

#### updateNeighbour()

Sets the neighbour of the control point and the neighbour's angle.

### Public Properties

#### syncNeighbor: (_Static_) _[Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)_

Dictates if neighbors must be kept in sync.

### Public Methods

#### setAngle(deg: _[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)_)

Sets the angle of inclination of the control point.

**Parameters** deg- The new angle of inclination in radians

#### origin(): _[Point](#Point)_

Gets the origin from which a line is drawn to the control point. It returns the previous point of the owner if it's the first control point and returns the current owner if it's not the first control point.

**returns** Origin of the control point as an instance of _[Point](#Point)_

#### asPoint(): _[Point](#Point)_
 
Gets the location of the control point.

**returns** the Point at which the control point is located.

#### x(): _[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)_

Gets the x-coordinate of the control point.

**returns** value of x-coordinate.

#### y(): _[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)_

Gets the y-coordinate of the control point.

**returns** value of y-coordinate.

#### xDelta(): _[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)_

Gets the delta value of the x-coordinate from the origin point

**returns** value of the delta.

#### yDelta(): _[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)_

Gets the delta value of the y-coordinate from the origin point

**returns** value of the delta.


#### translate(xDelta: _[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)_, yDelta: _[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)_)

Translates the control point to the specified distance from the current location.

**parameters** 

* xDelta - the distance between the current x-coordinate and the new x-coordinate.
* yDelta - the distance between the current y-coordinate and the new y-coordinate.

#### contains(pt: _[Point](#Point)_): _[Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)_

Check if the given point is in range of the current point.

**Parameters** pt - The point which is to be checked for range constraint.

**returns** `true` if the given point is in the range.

#### offsetFrom(pt: _[Point](#Point)_): _[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)_

Calculates the distance from the given point to the current point.

**Parameters** pt - The point from which the offset is to be calculated.

**returns** an object with the x & y offsets

#### draw(ctx: _[RenderingContext](https://developer.mozilla.org/en-US/docs/Web/API/RenderingContext)_)

Draws the control point on the canvas.
***
## LineSegment

Creates a line segment that connects one path point to the other and also a line segment that connects one control point to the other.

#### constructor(pt: _[Point](#Point)_, prev: _[LineSegment](#LineSegment)_)

creates a line segment from the given point and connects it to the previous line segment if available.

**parameters**

* pt -  the point from which the line segment has to be drawn.
* prev - the previous line segment in the path.

### Private properties

#### my: _[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)_

Self reference to the current object in scope.

### Private methods

#### init()

Initializes the class. This method behaves like a constructor.

### Public Properites

#### pt: _[Point](#Point)_

The path point from which the line segment is drawn.

#### ctrlPt1: _[ControlPoint](#ControlPoint)_

First control point of the path.

#### ctrlPt2: _[ControlPoint](#ControlPoint)_

Second control point of the path.

#### next: _[LineSegment](#LineSegment)_

Next line segment in the path.

#### prev: _[LineSegment](#LineSegment)_

Previous line segment in the path.

#### selectedPoint: _[Point](#Point)_

The specific point on the line segment that is currently selected.

### Public Methods

#### draw(ctx: _[RenderingContext](https://developer.mozilla.org/en-US/docs/Web/API/RenderingContext)_)

Draws the point, control points and the line segment making the path.

**parameters** ctx - the rendering context of the canvas.

#### toJSString(): _String_

Generates the JavaScript code for the line segment.

**retruns** JavaScript `bezierCurveTo()` command.

#### findInLineSegment(pos: _[Point](#Point)_): _[Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)_

Checks if the current mouse position is in range of either a path point or a control point.

TBA
