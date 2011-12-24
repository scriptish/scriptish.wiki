## Description

`GM_addStyle` adds CSS to a document by creating a `<style>` element and inserting it to the bottom of the `<head>`.

## Arguments

### `String` css

A string of CSS.

### `HTMLElement` node

Optional.  A DOM node to which you want the new style node to be appended.

## Examples

```javascript
GM_addStyle("body { color: white; background-color: black; } img { border: 0; }");
```

```javascript
GM_addStyle((<><![CDATA[
  body { color: white; background-color: black }
  img { border: 0 }
  .footer {width:875px;}
]]></>).toString());
```

```javascript
// Append the style to the body element
GM_addStyle("img { border: 2px solid #f00; }", document.body);
```

## Related Pages

[[Manual: API|Manual:-API]]