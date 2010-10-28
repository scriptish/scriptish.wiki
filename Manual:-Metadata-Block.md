## Syntax

The metadata block of a user script must have the following format:
```javascript
// ==UserScript==
// @key value_1 value_2 value_etc
// ==/UserScript==
```

It must use line comments `//` and not block comments `/* */`. Some keys have multiple values, and all keys and value(s) should be separated by spaces. The metadata block is contained within the `// ==UserScript==` starting line and the `// ==/UserScript==` ending line.

## Keys

Scriptish strives to be support common user script @keys, so if it does not support one provided by another user script engine then please [create an issue](http://github.com/erikvold/scriptish/issues) about that (if doesn't already exist). One difference between Scriptish and other user script engines however is that @keys and case insensitive in Scriptish, whereas in Greasemonkey for example @keys are case sensitive.

In addition to the @keys that other user script engines support, Scriptish supports a few more, listed below.

### @id

The id, a unique identifier, for the user script. This is only displayed to the user on [about:config](about:config), where it's used for user script preferences.

Example:
```javascript
// @id its-a-wonderful-userscript@someplace.com
```

### @name

The name of a user script, this is displayed to users in the Scriptish statusbar menu and on [about:addons](about:addons).

Example:
```javascript
// @name A Wonderful Script
```

### @namespace

This is used by other user script engines with @name to create a unique identifier, but because Scriptish uses @id this is not currently used, but it is still suggested as a possible way to group user scripts.

Example:
```javascript
// @namespace http://someplace.com
```

### @author

The original author of the user script, preferably with an e-mail.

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

The user script's version, this will be displayed the users in [about:addons](about:addons).

Example:
```javascript
// @version 2.0
```

### @description

A description for the user script, which is displayed to the user in [about:addons](about:addons).

Example:
```javascript
// @description This user script kicks ass by applying boot to booty.
```

### @homepage or @homepageURL

A homepage url for the user script.

```javascript
// @homepageURL http://someplace.com/userscripts/something-wonderful.html
```

### @updateURL

A update URL for the user script, the @version is required in order to use @updateURL.

The updateURL must be for a https:// url, in other words the update URL must be secure.

Note: If the updateURL is for a `.meta.js` file, then Scriptish will check `.meta.js` file for updates, and look for a `.user.js` file with the same filename, domain, and path. A `.meta.js` is usually used instead of a `.user.js` file in order to save bandwidth and improve response time.

```javascript
// @updateURL https://somedomain.com/downloads/cool-script.meta.js
```

### @icon or @iconURL

A icon url for the user script, displayed in [about:addons](about:addons) and notifications made from the GM_notification. The value can be a url to an image, or a data: url for an image.

Example:
```javascript
// @icon http://someplace.com/img/kickass.png
```

### @screenshot

A url for a screenshot for the user script, you have more than one of these. The image may be any typical image type that you could use on a website. You may also, optionally, provide a thumbnail version of the image.

Examples:
```javascript
// @screenshot http://something.com/some/path/img.jpg http://something.com/some/path/thumb.jpg
```

```javascript
// @screenshot http://something.com/some/path/img.jpg
```

### @include

Describes the url range on which the user script should run.

Example:
```javascript
// @include http://www.example.com/*
// @include http://*
// @include *
```

### @match

This comes from [Google Chrome User Scripts](http://dev.chromium.org/developers/design-documents/user-scripts), and it's similar to @include, but more strict.

### @exclude

Describes the url range to exclude (even if the page is @include'd), similar to @include above.

### @delay

The delay in milliseconds before running the user script.

### @resource

While the resourceName should comply with JavaScript identifier restrictions. Each @resource must have a unique name.

Each @resource is downloaded once, when the script is installed, and stored on the user's hard drive in the same folder as the the script. The URL specified may be relative to the URL that the script it is being from.

Example:
```javascript
// @resource resourceName http://www.example.com/example.png
```

### @require

Each @require is downloaded once, when the script is installed, and stored on the user's hard drive in the same folder as the script. The URL specified may be relative to the URL the script is installed from.

Example:
```javascript
// @require http://www.someplace.com/tools.js
```

### @jsversion

This is the version of javascript that the user script was built to work on, and will be run on, if supported. If the @jsversion provided is not acceptable the default will be used, the default is the highest version supported by the user's version of Firefox.

Example:
```javascript
// @jsversion 1.8
```

### @noframes

If this exists then the user script will not run in iframes.

No value should be given for @noframes, if one is provided then the line will be ignored.

Example:
```javascript
// @noframes
```
