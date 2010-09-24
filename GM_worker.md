## Description

`GM_worker` is intended to be an implementation of [Worker](https://developer.mozilla.org/En/DOM/Worker) available for use in a user script.

The problem with using `Worker` was that it is subject to the [same origin policy](https://developer.mozilla.org/En/Same_origin_policy_for_JavaScript) which meant that a user script could not create a `Worker` unless it knew of a script on the same origin as the website being modified that could be used for the `Worker`.

## Arguments

### `String` resourceName

This argument is the name of a resource provided by an @resource in the [[Metadata Block|Scriptish Manual: Metadata Block]].

## Returns

### `Worker`

#### Properties

##### `Function` onmessage

##### `Function` onerror

#### Methods

##### `Function` postMessage

##### `Function` terminate

## Example:

```javascript
// ==UserScript==
// @name         GM_woker test
// @namespace    gWorkerTest
// @include      *
// @resource     worker http://erikvold.com/tests/greasemonkey/gmWorker/worker.js
// ==/UserScript==
var worker = GM_worker("worker");
worker.onmessage=function(event) {
  alert(event.data);
};
worker.postMessage('hello world!');
```

Source of the worker.js
```javascript
onmessage = function(event) {
  postMessage(event.data);
  cancel();
  postMessage(event.data);
}
```