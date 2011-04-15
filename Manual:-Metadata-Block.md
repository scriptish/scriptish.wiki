## Syntax

The metadata block of a user script must have the following format:
```javascript
// ==UserScript==
// @key value_1 value_2 value_etc
// ==/UserScript==
```

It must use line comments `//` and not block comments `/* */`.  If a key has multiple values, those values must be space-separated.  The metadata block must be within the `// ==UserScript==` starting line and the `// ==/UserScript==` ending line.

**Note:** You can access your script's metadata at runtime with the [[GM_getMetadata]] api.

## Keys

Scriptish strives to support all @keys provided by other user script engines.  If there are any @keys you would like to see supported in Scriptish please [create an issue](http://github.com/erikvold/scriptish/issues) (if one doesn't already exist).

**Note:** Unlike other user script engines, Scriptish @keys are not case sensitive.

### @id <small style="color:green;">*(new in Scriptish!)*</small>

The id, a unique identifier, for the user script.  This is only displayed to the user in [about:config](about:config), where it's used for user script preferences.

```javascript
// @id its-a-wonderful-userscript@someplace.com
```

<br />

### @name

The name of a user script.  This is displayed to users in the Scriptish toolbar menu and in [about:addons](about:addons).

```javascript
// @name A Wonderful Script
```

<br />

### @namespace

This is used by other user script engines, in combination with @name, to create a unique identifier.  Since Scriptish uses @id this is not currently used, but is still suggested as a possible way to group user scripts.

```javascript
// @namespace http://someplace.com
```

<br />

### @author

The original author of the user script, preferably with an e-mail address.

```javascript
// @author Erik Vergobbi Vold <erikvvold@gmail.com>
```

**Note:**  We strongly recommend you use the format below, as it allows Scriptish to provide a better experience when presenting your user script in the Firefox 4 Add-on Manager.

```javascript
// @author Fname MNames LName <email@company.com> http://website-url.com/
```

<br />

### @contributor

A contributor to the user script.

```javascript
// @contributor Mary Jane <admin@420.com>
```

<br />

### @version

The user script's version.  This is displayed to the user in [about:addons](about:addons).

```javascript
// @version 2.0
```

<br />

### @description

A description of the user script.  This is displayed to the user in [about:addons](about:addons).

```javascript
// @description This user script kicks ass by applying boot to booty.
```

<br />

### @homepage or @homepageURL or @website <small>*(new in Scriptish!)*</small>

A homepage URL for the user script.  This is displayed to the user in [about:addons](about:addons).

```javascript
// @homepageURL http://someplace.com/userscripts/something-wonderful.html
```

<br/>

### @supportURL <small>*(new in Scriptish!)*</small>

A support URL, currently not used.

```javascript
// @supportURL http://github.com/erikvold/scriptish/issues
```

<br />

### @updateURL <small style="color:green;">*(new in Scriptish!)*</small>

An update URL for the user script.

The updateURL must be secure (i.e. a `https://` URL).

**Note:** `@version` is required when using `@updateURL`.

**Note:**  If the updateURL is for a `.meta.js` file Scriptish will check the `.meta.js` file for updates.  If it is determined a new script version is available, Scriptish will look for a `.user.js` file with the same file name, domain, and path.  A `.meta.js` is typically used instead of the `.user.js` file to save bandwidth and improve response time.

```javascript
// @updateURL https://somedomain.com/downloads/cool-script.meta.js
```

<br />

### @icon, @iconURL or @defaulticon <small>*(new in Scriptish!)*</small>

An icon URL for the user script.  This is displayed to the user in notifications made through GM_notification and in [about:addons](about:addons).  The value can be a URL to an image, or a `data:` URL for an image.

```javascript
// @icon http://someplace.com/img/kickass.png
```

**Note:** a 64px version of the icon can be provided following the icon url, like so:

```javascript
// @icon http://someplace.com/img/kickass.png http://someplace.com/img/kickass64.png
```

See `@icon64` below for more information on the 64px version.

<br />

### @icon64 or @icon64URL <small>*(new in Scriptish!)*</small>

A 64px icon URL for the user script.  This is displayed to the user in a user script's details page within [about:addons](about:addons).  The value can be a URL to an image, or a `data:` URL for an image.

```javascript
// @icon64 http://someplace.com/img/kickass64.png
```

<br/>

### @screenshot <small>*(new in Scriptish!)*</small>

A screenshot URL for the user script.  Multiple @screenshot keys are allowed.  The image may be of any type that you could use on a website. You may also, optionally, provide a thumbnail version of the image as @screenshot's second value.

```javascript
// @screenshot http://something.com/some/path/img.jpg http://something.com/some/path/thumb.jpg
```

```javascript
// @screenshot http://something.com/some/path/img.jpg
```

<br />

### @domain <small>*(new in Scriptish!)*</small>

Describes the domain name(s) a user script is allowed to run on and access through [GM_xmlhttpRequest](http://wiki.greasespot.net/GM_xmlhttpRequest). If @domain is not defined, it is assumed the user script needs access to all domains.  Multiple @domain keys are allowed.

**Note:** Explicitly stating the domain name(s) your user script needs to access is highly recommended, since it will provide your users with a better understanding of your script.

```javascript
// @domain google.com
// @domain www.google.com
```

<br />

### @include

Describes the URL range on which the user script should run.  Multiple @include keys are allowed.

```javascript
// @include http://www.example.com/*
// @include http://*
// @include *
```

**Note:** `@include` may also be a [regular expression](https://developer.mozilla.org/en/JavaScript/Guide/Regular_Expressions) literal, but only the `i` flag is recognized (for case-insensitivity).

```javascript
// @include /^https?:\/\/(?:www\.)?google\.com\/something\//i
```

<br />

### @match

This comes from [Google Chrome user scripts](http://dev.chromium.org/developers/design-documents/user-scripts), and is a stricter version of @include.  See [Google Chrome's documentation on Match Patterns](http://code.google.com/chrome/extensions/match_patterns.html) for further details.

```javascript
// @match http://*
// @match http://*.google.com/*
// @match http://www.google.com/*
```

<br />

### @exclude

Describes the URL range to exclude (even if the page is @include'd).  The value format is the same as @include.

<br />

### @run-at <small>*(new in Scriptish!)*</small>

This idea comes from the [Google Chrome user script documentation](http://dev.chromium.org/developers/design-documents/user-scripts) (but was implemented first by Scriptish, and [is still not implemented by Google Chrome](http://code.google.com/p/chromium/issues/detail?id=61856)), and specifies when Scriptish will run user scripts.  Scriptish (and Greasemonkey) load scripts on `document-end` by default, whereas Google Chrome loads scripts on `document-idle` by default.

The possible values for `@run-at`, in order of occurrence, are `document-start`, `document-end`, `document-idle`, and `window-load`.

#### Early Injection

Runs a script at the start of a page's life cycle.

```javascript
// @run-at document-start
```

#### DOM Ready Injection

Runs a script when the `DOMContentLoaded ` event fires.

```javascript
// @run-at document-end
```

#### Idle Injection

Runs a script some time between `document-end` and immediately after the `window-load` (i.e. `window.onload()`) event fires.

```javascript
// @run-at document-idle
```

#### Load Injection

Runs a script when the `window.onload()` event fires.

```javascript
// @run-at window-load
```

<br/>

### @priority <small style="color:green;">*(new in Scriptish!)*</small>

Specifies a script's priority level.  The greater the number the greater the priority.  If two or more scripts have the same `@run-at` value, then `@priority` will determine the execution order (scripts are also delayed in this order).

```javascript
// @priority 1  // higher priority
// @priority -1  // lower priority
// @priority -100  // very low priority
// @priority 0 // default value
```

<br />

### @delay <small style="color:green;">*(new in Scriptish!)*</small>

Specifies a delay, in milliseconds, before the user script is ran.

```javascript
// @delay 1000
```

<br />

### @resource

The resourceName value (see example below) must comply with JavaScript identifier restrictions.  Each @resource must have a unique name.

Each @resource is downloaded during the user script installation and stored on the user's hard drive in the same folder as the script. The @resource URL may be relative to the user script's download location.

```javascript
// @resource resourceName http://www.example.com/example.png
// @resource resourceName2 /example2.png
```

<br />

### @require

Each @require is downloaded during the user script installation and stored on the user's hard drive in the same folder as the script. The @require URL may be relative to the user script's download location.

```javascript
// @require http://www.someplace.com/tools.js
// @require /tools2.js
```

<br />

### @jsversion <small style="color:green;">*(new in Scriptish!)*</small>

Specifies the version of JavaScript the user script was built to work on and, if supported, will be run on.  If the @jsversion provided is not acceptable the default (the highest version supported by the user's browser) will be used.

```javascript
// @jsversion 1.8
```
<br />

### @noframes <small style="color:green;">*(new in Scriptish!)*</small>

If this key exists the user script will not run in iframes.

No value should be given for @noframes.  If a value is provided the line will be ignored.

```javascript
// @noframes
```
