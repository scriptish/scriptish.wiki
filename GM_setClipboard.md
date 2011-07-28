## Description

`GM_setClipboard` will allow you to add data to the clipboard.

## Arguments

### `String` data

Some data to put in to the clipboard.

### `String` type

Optional.  The type of data to add to the clipboard.  Scriptish 0.1 only supports `type = 'text'`, but will support other types in the future.  Defaults to `text`.

**Update**: Scriptish 0.1.4 supports type "html".

## Returns

`undefined`

## Example

```javascript
GM_setClipboard('hello clipboard!'); // saves 'hello clipboard!' to the clipboard
```