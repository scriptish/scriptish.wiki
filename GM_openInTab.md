## Description

This method opens the specified URL in a new tab, or optionally an existing tab with a matching URL.

## Arguments

### `String` url

The URL to open in a new tab.

### `Boolean` reuseTab  <small>*(new in Scriptish!)*</small>

Optional.  If true, Scriptish will attempt to switch to an existing tab which matches the URL specified in the first argument.

## Returns

`Window` window

The window containing the tab Scriptish created or was able to reuse.

## Examples

```javascript
GM_openInTab("https://www.google.com/");
```

```javascript
GM_openInTab("https://www.google.com/", true);
```