## Description

This function will safely parse a string of HTML and return a document object. It cleans the provided HTML by removing tags like `<script>`, `<style>`, `<head>`, `<body>`, `<title>`, and `<iframe>`, and it will also remove all JavaScript, including element attributes that contain JavaScript.

## Arguments

### `String` HTMLString

A string of HTML.

## Returns

### [`document`](https://developer.mozilla.org/en/DOM/document)

## Example

```javascript
// ==UserScript==
// @id           safehtmlparser-test@erikvold.com
// @name         GM_safeHTMLParser Test
// @namespace    test
// @include      *
// @author       Erik Vergobbi Vold <erikvvold@gmail.com>
// @license      MIT
// ==/UserScript==

GM_xmlhttpRequest({
  method: "GET",
  url: "http://erikvold.com/",
  onload: function(response) {
    var doc = GM_safeHTMLParser(response.responseText);
    alert(doc.getElementById("hcard-Erik-Vergobbi-Vold").innerHTML);
  }
});
```