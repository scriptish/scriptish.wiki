## Syntax

The metadata block of a user script must have the following format:
```javascript
// ==UserScript==
// @key value_1 value_2 value_etc
// ==/UserScript==
```

It must use line comments `//` and not block comments `/* */`.  If a key has multiple values, those values must be space-separated.  The metadata block must be within the `// ==UserScript==` starting line and the `// ==/UserScript==` ending line.

## Keys

Scriptish strives to support all @keys provided by other user script engines.  If there are any @keys you would like to see supported in Scriptish please [create an issue](http://github.com/erikvold/scriptish/issues) (if one doesn't already exist).

**Note:** Unlike other user script engines, Scriptish @keys are not case sensitive.

### @id

The id, a unique identifier, for the user script.  This is only displayed to the user in [about:config](about:config), where it's used for user script preferences.

Example:
```javascript
// @id its-a-wonderful-userscript@someplace.com
```

### @name

The name of a user script.  This is displayed to users in the Scriptish toolbar menu and in [about:addons](about:addons).

Example:
```javascript
// @name A Wonderful Script
```

### @namespace

This is used by other user script engines, in combination with @name, to create a unique identifier.  Since Scriptish uses @id this is not currently used, but is still suggested as a possible way to group user scripts.

Example:
```javascript
// @namespace http://someplace.com
```

### @author

The original author of the user script, preferably with an e-mail address.

Example:
```javascript
// @author Erik Vergobbi Vold <erikvvold@gmail.com>
```

### @contributor

A contributor to the user script.

Example:
```javascript
// @contributor Mary Jane <admin@420.com>
```

### @version

The user script's version.  This is displayed to the user in [about:addons](about:addons).

Example:
```javascript
// @version 2.0
```

### @description

A description of the user script.  This is displayed to the user in [about:addons](about:addons).

Example:
```javascript
// @description This user script kicks ass by applying boot to booty.
```

### @homepage or @homepageURL

A homepage URL for the user script.  This is displayed to the user in [about:addons](about:addons).

```javascript
// @homepageURL http://someplace.com/userscripts/something-wonderful.html
```

### @updateURL

An update URL for the user script.  @version is required in order to use @updateURL.

The updateURL must be secure (i.e. a `https://` URL).

**Note:**  If the updateURL is for a `.meta.js` file Scriptish will check the `.meta.js` file for updates.  If it is determined a new script version is available, Scriptish will look for a `.user.js` file with the same file name, domain, and path.  A `.meta.js` is typically used instead of the `.user.js` file to save bandwidth and improve response time.

```javascript
// @updateURL https://somedomain.com/downloads/cool-script.meta.js
```

### @icon or @iconURL

An icon URL for the user script.  This is displayed to the user in notifications made through GM_notification and in [about:addons](about:addons).  The value can be a URL to an image, or a `data:` URL for an image.

Example:
```javascript
// @icon http://someplace.com/img/kickass.png
```

### @screenshot

A screenshot URL for the user script.  Multiple @screenshot keys are allowed.  The image may be of any type that you could use on a website. You may also, optionally, provide a thumbnail version of the image as @screenshot's second value.

Examples:
```javascript
// @screenshot http://something.com/some/path/img.jpg http://something.com/some/path/thumb.jpg
```

```javascript
// @screenshot http://something.com/some/path/img.jpg
```

### @include

Describes the URL range on which the user script should run.  Multiple @include keys are allowed.

Example:
```javascript
// @include http://www.example.com/*
// @include http://*
// @include *
```

### @match

This comes from [Google Chrome User Scripts](http://dev.chromium.org/developers/design-documents/user-scripts), and is a stricter version of @include.  See [Google Chrome's documentation on Match Patterns](http://code.google.com/chrome/extensions/match_patterns.html) for further details.

Example:
```javascript
// @match http://*
// @match http://*.google.com/*
// @match http://www.google.com/*
```

### @exclude

Describes the URL range to exclude (even if the page is @include'd).  The value format is the same as @include.

### @run-at

This comes from [Google Chrome User Scripts](http://dev.chromium.org/developers/design-documents/user-scripts). Scriptish (and Greasemonkey) loads scripts on `// @run-at document-end` by default, which is unlike Google Chrome which runs scripts on `// @run-at document-idle` by default.

The possible values for `@run-at` are `document-start`, `document-end`, `document-idle`, and `window-load`; they all occur in this order as well.

#### Early Injection

Runs a script at the start of a page's lifecycle.

```javascript
// @run-at document-start
```

#### DOM Ready Injection

Runs a script when the `DOMContentLoaded ` event fires.

```javascript
// @run-at document-end
```

#### Idle Injection

Runs a script sometime between `document-end` and immediately after the `window-load` (ie: `window.onload()`) event fires.

Example:
```javascript
// @run-at document-idle
```

#### Load Injection

Runs a script when the `window.onload()` event fires.

Example:
```javascript
// @run-at window-load
```

### @delay

Specifies a delay, in milliseconds, before the user script is ran.

Example:
```javascript
// @delay 1000
```

### @resource

The resourceName value (see example below) must comply with JavaScript identifier restrictions.  Each @resource must have a unique name.

Each @resource is downloaded during the user script installation and stored on the user's hard drive in the same folder as the script. The @resource URL may be relative to the user script's download location.

Example:
```javascript
// @resource resourceName http://www.example.com/example.png
// @resource resourceName2 /example2.png
```

### @require

Each @require is downloaded during the user script installation and stored on the user's hard drive in the same folder as the script. The @require URL may be relative to the user script's download location.

Example:
```javascript
// @require http://www.someplace.com/tools.js
// @require /tools2.js
```

### @jsversion

Specifies the version of JavaScript the user script was built to work on and, if supported, will be run on.  If the @jsversion provided is not acceptable the default (the highest version supported by the user's browser) will be used.

Example:
```javascript
// @jsversion 1.8
```

### @noframes

If this key exists the user script will not run in iframes.

No value should be given for @noframes.  If a value is provided the line will be ignored.

Example:
```javascript
// @noframes
```
