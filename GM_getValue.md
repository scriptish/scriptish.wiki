## Description

`GM_getValue` retrieves a stored user script value created by [[GM_setValue]].

## Arguments

### `String` name

The name of the value to retrieve.

### defaultValue

Optional.  The value to return if the `name` value is not found.

## Returns

`String`, `Int`, or `Bool` if the preference was found

`defaultValue` if the preference was not found

## Example

```javascript
GM_setValue("isCurrent", true);
GM_log("Is this script current? " + GM_getValue("isCurrent", false));
```


## Related Pages

[[Manual: API|Manual:-API]]