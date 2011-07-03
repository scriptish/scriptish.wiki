## Description

This function sends messages to either the [Firebug Console](http://getfirebug.com/wiki/index.php/Console_Panel), [Web Console](https://developer.mozilla.org/en/Using_the_Web_Console), or [Error Console](https://developer.mozilla.org/en/Error_Console).

**Note:** If you aren't seeing anything, go to [about:config](about:config) and make sure that `javascript.options.showInConsole` and `javascript.options.strict` are both set to `true`.

## Arguments

### `String` message

A message to be displayed in the console.

## Returns

`undefined`

## Example

```javascript
GM_log('something broke here...');
```