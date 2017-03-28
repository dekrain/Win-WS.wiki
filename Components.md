Win OS interface is built using **components**. Most of these is ported from Snap! version. [Image](#image) object is first object created in JS version.

# Design
These object are used to create layout of User Interface.

## Box
`$BOX` object is simple rectangle that can have 1 color.
```javascript
function createBox(bounds, color, children);
```
* `bounds` - an array of [x, y, width, height]
* `color` - a string representing color
* `children` - an array of child objects  (Not inherited coordinates)

## Image
`$IMAGE` object is first object created in JS version. Image object can draw image on a screen.
```javascript
function createImage(position, image);
```
* `position` - is an array of [x, y] (width & height is got from image)
* `image` - an image object (`Image`, `HTMLCanvasElement`, etc.)

## Text
`$TEXT` object is object representing some text.
```javascript
function createText(position, text, size, color);
```
* `position` - look at [Image](#image) section.
* `text` - text to display
* `size` - size of the text in pixels
* `color` - color of text

# Interactive
These are object used to create interactive User Interface.

## Clickable
`$CLICKABLE` object is object that does an action when clicked
```javascript
function createClickable(bounds, action, box);
```
* `bounds` - when mouse is clicked on this field, it runs an action
* `action` - action to run when mouse clicked
* `box` - is a object to display the bounds (it can be simple [empty](#empty) object).

## State
`$STATE` object is object that can hold some states to switch later.
```javascript
function createState(states, state);
```
* `states` - an array that have objects "states"
* `state` (opt) - is number that holds id of actual state (default: 0)

# Misc
These are object that are used to misc. purposes.

## Dummy
`$DUMMY` is object that just have child objects.
```javascript
function createDummy(children);
```
* `children` - sub-objects

## Empty
`$EMPTY` is placeholder that defines as nothing used in eg. [`$STATE`](#state) as empty state & [`$CLICKABLE`](#clickable) as `box` object.