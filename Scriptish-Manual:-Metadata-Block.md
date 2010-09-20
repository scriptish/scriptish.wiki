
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

### @name

### @namespace

### @author

### @contributor

### @version

### @description

### @homepageURL

### @icon or @iconURL

### @include

### @match

### @exclude

### @resource

### @require

### @jsversion

### @noframes

### @unwrap