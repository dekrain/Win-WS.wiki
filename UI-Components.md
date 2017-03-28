In previous page, I described basic (core) components. In this article, I'll describe custom components to create User Interface in simple way.

As custom components I mean functions that creates group of core objects to create UI element (macro).

## Popup
First custom component, popup is a window with visible name & text & buttons (with `X` button).
```javascript
function createPopup(title, message, buttons);
/*
[POPUP]
--$BOX // background
----$BOX // actionbar
----$TEXT // Title
----$TEXT // Window text
----$CLICKABLE // X Button
------$BOX
--------$TEXT // "X"
...
----[Button] // n-th button (see #button)
...
*/
```
* `title` - title of window
* `message` - body text of window
* `buttons` - an array of [text, action]

## Button
A button used to create windows (and more)
```javascript
function createButton(text, action, color, position);
/*
[BUTTON]
--$CLICKABLE // Because you can click the button
----$BOX // To give button some color
------$TEXT // To display text on it
*/
```
* `text` - Isn't it just simple? :P
* `action` - Same as in [`$CLICKABLE`](Components#clickable)
* `color` - \_(^.^)_/
* `position` - [x, y, w, h]

## Simple Popup
```
[   Example window    |X]
[ Hello!                ]
[  [OK]        [CANCEL] ]
```
```javascript
createSimplePopup('Example window', 'Hello!', ()=>{}, true);
```
```javascript
function createSimplePopup(title, text, action, cancel);
/*
[SimplePopup]
--[Popup]
----[BUTTON text='OK']
#if cancel
----[BUTTON text='CANCEL']
#endif
*/
```
* `title` - see [`[POPUP]`](#popup)
* `text` - ^^^^^^^^^
* `action` - fires when `OK` button is clicked
* `cancel` (boolean) - show cancel button?

### Remarks
When any of buttons (OK or CANCEL) is clicked, it removes the dialog from the world (OK - after calling `action`).

## Shortcut
Perfect for desktop :P
```javascript
function createShortcut(position, color, name, action);
/*
[SHORTCUT]
--$CLICKABLE
----$BOX
------$TEXT
*/
```
* `position` `color` - just look in definition of other objects
* `name` - name to display
* `action` - fires function like real shortcuts launches apps

### Image Shortcut
A shortcut using new [`$IMAGE`](Components#image) object.
```javascript
function createShortcutImg(pos, image, name, act);
/*
[SHORTCUT_IMG]
--$CLICKABLE
----$DUMMY
------$IMAGE // An image ^.^
------$TEXT
*/
```
* `image` - in this version instead of color, you can apply image from file