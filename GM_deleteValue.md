## Description

`GM_deleteValue` removes a stored user script preference.

## Arguments

### `String` name

The name of the preference to delete.

## Returns

`undefined`

## Example

```javascript
GM_setValue("isCurrent", true);
GM_deleteValue("isCurrent");
```