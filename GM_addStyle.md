## Description

`GM_addStyle` adds CSS to a document by creating a `<style>` element and inserting it to the bottom of the `<head>`.

## Arguments

### `String` css

A string of CSS.

### `HTMLElement` node

A DOM node in which you want the style node that will be created to be inserted.

## Example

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