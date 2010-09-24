## Description

`GM_registerMenuCommand` allows a user script to add a menu item to Scriptish's add-ons bar menu which issues a command when clicked.

## Arguments

### `String` caption

A caption for the menu item.

### `Function` commandFunc

The function to executed when this menu item is clicked.

### `String` accelKey

A single character or keycode that can trigger the command.

### `String` accelModifiers

A string listing modifiers that must be pressed with the accelKey. If there's more than one, then they should be separated with spaces. Available modifiers are: shift, alt, meta, control, and accel.

### `String` accessKey

A single character that can be used to jump to the command when the menu is open. It should be a letter in the caption.

## Returns

`undefined`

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
