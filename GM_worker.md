**IMPORTANT: Due to changes in Firefox's Worker functionality ([bug 608142](https://bugzilla.mozilla.org/show_bug.cgi?id=608142)), GM_worker has been removed from Scriptish.**

This page has been retained for archival purposes.

## Description

`GM_worker` is intended to be an implementation of [Worker](https://developer.mozilla.org/En/DOM/Worker) available for use in a user script.

The problem with using a `Worker` is that it follows the [same origin policy](https://developer.mozilla.org/En/Same_origin_policy_for_JavaScript).  For our purposes, this means a user script could not create a `Worker` unless it knew of an appropriate script on the same origin as the website being modified.  `GM_worker` is not subject to this policy.

## Arguments

### `String` resourceName

This argument is the name of a resource provided by an @resource in the [[Metadata Block|Manual:-Metadata-Block]].

## Returns

[`Worker`](https://developer.mozilla.org/En/DOM/Worker) with the following:

#### Properties

`Function` onmessage

`Function` onerror

#### Methods

`Function` postMessage

`Function` terminate

## Example

```javascript
// ==UserScript==
// @name         GM_worker test
// @namespace    gWorkerTest
// @include      *
// @resource     worker http://erikvold.com/tests/greasemonkey/gmWorker/worker.js
// ==/UserScript==
var worker = GM_worker("worker");
worker.onmessage = function(event) {
  alert(event.data);
};
worker.postMessage('hello world!');
```

<br />

Source of the worker.js:
```javascript
onmessage = function(event) {
  postMessage(event.data);
}
```