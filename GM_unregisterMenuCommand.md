## Description

`GM_unregisterMenuCommand` allows a user script to remove a menu item from Scriptish's toolbar button and the Scriptish 'Tools' menu, which are created with [[GM_registerMenuCommand]].

**Note:** No menu command is provided to the user when the user script is being run on a iframe window.

## Arguments

### `Function` commandID

The [UUID](http://en.wikipedia.org/wiki/Universally_unique_identifier) of a menu item created with [[GM_registerMenuCommand]].

## Returns

`Boolean` True if a menu item was removed.

## Examples

```javascript
var menuID = GM_registerMenuCommand("Hello, world (simple)", function() {alert("Hello World!");});  // adds a menu item
GM_unregisterMenuCommand(menuID);  // removes a menu item
```
