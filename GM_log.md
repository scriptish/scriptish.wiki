## Description

This function sends messages to the [Error Console](https://developer.mozilla.org/en/Error_Console), as well as either the [Firebug Console](http://getfirebug.com/wiki/index.php/Console_Panel) or [Web Console](https://developer.mozilla.org/en/Using_the_Web_Console).

`GM_log` is an alias for `console.log(...)` and only exists for backwards and Greasemonkey compatibility.

**Note:** If you aren't seeing anything, go to [about:config](about:config) and make sure that `javascript.options.showInConsole` and `javascript.options.strict` are both set to `true`.

## Arguments

### `Object` message, ...

One or more messages to be displayed in the console.

## Returns

`undefined`

## Example

```javascript
GM_log('something broke here...', {a:1, b:3} /*, ... */);
```