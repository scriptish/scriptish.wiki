## Description

`GM_registerMenuCommand` allows a user script to add a menu item to Scriptish's status bar menu which calls a function when clicked.

**Note:** No menu command is provided to the user when the user script is being run on a iframe window.

## Arguments

### `String` caption

A caption for the menu item.

### `Function` commandFunc

The function executed when this menu item is clicked.

### `String` accelKey

A single character or key code that can trigger the command.

### `String` accelModifiers

A string listing modifiers which must be pressed with the accelKey. If there is more than one, then they should be separated with spaces.  Available modifiers are: shift, alt, meta, control, and accel.

### `String` accessKey

A single character that can be used to jump to the command when the menu is open. It should be a letter in the caption.

## Returns

`String` [UUID](http://en.wikipedia.org/wiki/Universally_unique_identifier)

## Examples

```javascript
GM_registerMenuCommand("Hello, world (simple)", helloSimple);
```

```javascript
GM_registerMenuCommand("Hello, world!", hello, "e", "control", "h");
```

```javascript
GM_registerMenuCommand("Hello, world! (again)", hello2, "e", "shift alt", "w");
```
