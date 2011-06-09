## Description

`GM_xmlhttpRequest` is a cross-origin version of [XMLHttpRequest](https://developer.mozilla.org/en/XMLHttpRequest).  The beauty of this function is that a user script can make requests that *do not* use the same-origin policy, creating opportunities for powerful mashups.

## Arguments

### `Object` obj

A single object with properties defining the request behavior.

* `String` **method:** The HTTP method to utilize.  Currently only "GET" and "POST" are supported.
* `String` **url:** The URL to which the request will be sent.  This value may be relative to the page the user script is running on.
* `Function` **onload:** _Optional._  A function called if the request finishes successfully.  Passed a Scriptish response object (see below).
* `Function` **onerror:** _Optional._  A function called if the request fails.  Passed a Scriptish response object (see below).
* `Function` **onreadystatechange:** _Optional._  A function called whenever the request's `readyState` changes.  Passed a Scriptish response object (see below).
* `String` **data:** _Optional._  Content to send as the body of the request.
* `Object` **headers:** _Optional._  An object containing headers to be sent as part of the request.
* `Boolean` **binary:** _Optional._  Forces the request to send `data` as binary.  Defaults to `false`.
* `Boolean` **mozBackgroundRequest:** _Optional._  If `true` security dialogs will not be shown, and the request will fail.  Defaults to `true`.
* `String` **user:** _Optional._  The user name to use for authentication purposes.  Defaults to the empty string `""`.
* `String` **password:** _Optional._  The password to use for authentication purposes.  Defaults to the empty string `""`.
* `String` **overrideMimeType:** _Optional._  Overrides the MIME type returned by the server.
* `Boolean` **ignoreCache:** _Optional._  Forces a request to the server, bypassing the cache.  Defaults to `false`.
* `Boolean` **ignoreRedirect:** _Optional._  Forces the request to ignore both temporary and permanent redirects.
* `Boolean` **ignoreTempRedirect:** _Optional._  Forces the request to ignore only temporary redirects.
* `Boolean` **ignorePermanentRedirect:** _Optional._  Forces the request to ignore only permanent redirects.
* `Boolean` **failOnRedirect:** _Optional._  Forces the request to fail if a redirect occurs.
* `Integer` **redirectionLimit:** _Optional._  Range allowed: 0-10.  Forces the request to fail if a certain number of redirects occur.
  * <small>Note:  A `redirectionLimit` of `0` is equivalent to setting `failOnRedirect` to `true`.</small>

**Note:**  If both are set, `redirectionLimit` will take priority over `failOnRedirect`.

**Note:**  When `ignore*Redirect` is set and a redirect is encountered the request will still succeed, and subsequently call `onload`.  `failOnRedirect` or `redirectionLimit` exhaustion, however, will produce an error when encountering a redirect, and subsequently call `onerror`.

## Response Object

* `String` **responseText:** The state of the request.  Refer to https://developer.mozilla.org/en/XMLHttpRequest#Properties
* `Integer` **readyState:** The response to the request in text form.
* `String` **responseHeaders:** The string value of all response headers.  `null` if no response has been received.
* `Integer` **status:** The HTTP status code from the server.  `null` if the request hasn't yet completed, or resulted in an error.
* `String` **statusText:** The entire HTTP status response string from the server.  `null` if the request hasn't yet completed, or resulted in an error.
* `String` **finalUrl:** The final URL used for the request.  Takes redirects into account.  `null` if the request hasn't yet completed, or resulted in an error.

## Returns

### `Object` obj

* `Function` abort

Aborts the associated request if it has already been sent.

## Examples

```javascript
var ret = GM_xmlhttpRequest({
  method: "GET",
  url: "http://www.github.com",
  onload: function(res) {
    GM_log(res.responseText);
  }
});
```
