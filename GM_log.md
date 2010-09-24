## Description

Send log messages to the Error Console. If you aren't seeing anything in there then go to [about:config](about:config) and make sure that the following settings are set to true: `javascript.options.showInConsole` and `javascript.options.strict`

## Arguments

### `String` message

A message to be displayed in the Error Console.

## Returns

### `void`

## Example:

```javascript
GM_log('something broke here...');
```