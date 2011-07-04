A smarter `console`, ensuring the availability of the `log`, `debug`, `warn`, `error`, `info`, and `trace` methods regardless of the console implementation ([Firebug Console](http://getfirebug.com/wiki/index.php/Console_Panel), [Web Console](https://developer.mozilla.org/en/Using_the_Web_Console) or [Error Console](https://developer.mozilla.org/en/Error_Console)).

While the aforementioned methods are available using any console, some present the information in a better fashion than others.  For that reason, Scriptish will attempt to pick a console in the following order:

### 1. Firebug

Firebug is a very popular and powerful development add-on for Firefox, offering a suite of useful tools.

Firebug's console natively supports the methods mentioned above, as well as:  `assert`, `dir`, `dirxml`, `group`, `groupEnd`, `time`, `timeEnd`, `count`, `profile` and `profileEnd`.

Please refer to Firebug's [logging](http://getfirebug.com/logging) page for details regarding the use of this console.

<br/>

### 2. Web Console

While not as full-featured as Firebug, the Web Console has the advantage of being integrated with the product as of Gecko 2.0 (Firefox 4 / Thunderbird 3.3 / SeaMonkey 2.1).

Please refer to Mozilla's [Using the Web Console](https://developer.mozilla.org/en/Using_the_Web_Console) page for details regarding the use of this console.

<small>**Note:** As of Gecko 6.0 (Firefox 6 / Thunderbird 6 / SeaMonkey 2.3) the Web Console implements its own `trace` method.  Older versions will use Scriptish's implemention.</small>

<br/>

### 3. Error Console

The Error Console, also integrated, has been deprecated in favor of the newer Web Console as of Gecko 2.0 (Firefox 4 / Thunderbird 3.3 / SeaMonkey 2.1).  It is still available, if enabled manually, and provides basic logging functionality.

Please refer to Mozilla's [Error Console](https://developer.mozilla.org/en/error_console) page for details regarding the use of this console.

<small>**Note:** The Error Console's `trace` method is implemented by Scriptish.</small>

<hr/>

### Examples

```javascript
// Log a simple string
console.log("Hello World!");

// Log a simple string again
// `GM_log` simply calls `console.log`
GM_log("Hello World!");

// Log an array
console.log(["Hello", "World!"]);
```

```javascript
// Log an error
// Firebug and the Web Console will present this in a special style
console.error("Something bad happened!");
```

```javascript
// Log a stack trace (http://en.wikipedia.org/wiki/Stack_trace)
function myFunc() {
  console.trace();
}

function myOtherFunc() {
  myFunc();
}

myOtherFunc();
```