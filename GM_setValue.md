## Description

`GM_setValue` sets a stored user script preference.

## Arguments

### `String` name

The name of the preference to create.

### `String Boolean Integer` value

The data to be associated with the preference.

## Returns

`String Boolean Integer`

## Examples

```javascript
GM_log("Is this script current? " + GM_setValue("isCurrent", true));
```

**OR**

```javascript
GM_setValue("isCurrent", true);
GM_log("Is this script current? " + GM_getValue("isCurrent", false));
```