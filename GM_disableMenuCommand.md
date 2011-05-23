## Description

`GM_disableMenuCommand` allows a user script to disable an enabled menu item from Scriptish's toolbar button and 'Tools' menu, which is created with [[GM_registerMenuCommand]].

**Note:** No menu command is provided to the user when the user script is being run on a iframe window.

## Arguments

### `String` commandID

The [UUID](http://en.wikipedia.org/wiki/Universally_unique_identifier) of a menu item created with [[GM_registerMenuCommand]].

## Returns

`Boolean` True if the menu item was disabled.  False if a matching menu item was not found.

## Examples

```javascript
var menuID = GM_registerMenuCommand("Hello, world (simple)", function() {alert("Hello World!");});  // adds a menu item
GM_disableMenuCommand(menuID);  // disables a menu item
GM_enableMenuCommand(menuID);  // enables a menu item
```
