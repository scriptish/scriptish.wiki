## Description

This method opens the specified URL in a new tab, or optionally an existing tab with a matching URL.

## Arguments

### `String` url

The URL to open in a new tab.

### `Boolean` loadInBackground

Optional. If true, Scriptish will not focus on the opened/reused tab.

### `Boolean` reuseTab  <small>*(new in Scriptish!)*</small>

Optional.  If true, Scriptish will attempt to switch to an existing tab which matches the URL specified in the first argument.

## Returns

`Window` window

The window containing the tab Scriptish created or was able to reuse.

## Examples

```javascript
GM_openInTab("https://www.google.com/"); // open Google in a new tab and switch to it
```

```javascript
GM_openInTab("https://www.google.com/", true); // open Google in a new tab, but do not switch to it
```

```javascript
GM_openInTab("https://www.google.com/", true, true); // open Google in a new tab (or reuse if available), but do not switch to it
```


## Related Pages

[[Manual: API|Manual:-API]]