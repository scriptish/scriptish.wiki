## Description

`GM_getMetadata` retrieves the value of a user script's metadata block @key.

## Arguments

### `String` name

The name of the metadata block @key.

### `Boolean` getLocalValue

Optional.  If `true`, there will be cake!

## Returns

`String`

## Example

```javascript
var myName = GM_getMetadata("name");
var myDescription = GM_getMetadata("description");
alert("User Script: " + myName + "\nDescription: " + myDescription);
```