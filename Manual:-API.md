Scriptish offers a few API methods which provide extra functionality to user scripts.

## Headers

### [[Metadata Block|Manual:-Metadata-Block]]

Using a specially formatted block of JavaScript comments Scriptish is able to read metadata about a user script.  This is used by a user script author to pass Scriptish information such as who wrote or contributed to the script, conditions under which the script should be used, licensing details, dependencies, etc.

## Constants

### GM_updatingEnabled

Always equal to `true`.  Check if this exists to see if your user script engine supports @updateURL.

## Values

### [[GM_deleteValue]]

This function will remove a user script preference.

### [[GM_getValue]]

This function will retrieve a user script preference.

### [[GM_listValues]]

This function will return a list of a user script's preferences.

### [[GM_setValue]]

This function will set a user script preference.

## Resources

**Note:** Resources are included with a [[Metadata Block's|Manual:-Metadata-Block]] @resource key.

### [[GM_getResourceText]]

This function will return the plain text content of a @resource.

### [[GM_getResourceURL]]

This function will return the contents of the @resource as a data: URL.

## User Interface

### [[GM_log]]

This function sends messages to the Error Console.

### [[GM_notification]] <small>*(new in Scriptish!)*</small>

This function sends a Growl-style notification/message to the user.

### [[GM_openInTab]]

This function opens a URL in a new tab.

### [[GM_registerMenuCommand]]

This function will add a menu item to the Scriptish statusbar menu which runs a provided command when clicked.

### [[GM_setClipboard]] <small>*(new in Scriptish!)*</small>

This function will save data to the clipboard.

## Other

### [[GM_addStyle]]

This function takes a string of CSS and adds it to the page.

### [[GM_cryptoHash]] <small>*(new in Scriptish!)*</small>

This function will allow you to easily hash a string.

### [[GM_safeHTMLParser]] <small>*(new in Scriptish!)*</small>

This function will safely parse a string of HTML and return a document object. It cleans the provided HTML by removing tags like `<script>`, `<style>`, `<head>`, `<body>`, `<title>`, and `<iframe>`, and it will also remove all JavaScript, including element attributes that contain JavaScript.

### [GM_xmlhttpRequest](http://wiki.greasespot.net/GM_xmlhttpRequest)

This function is a cross-origin version of XMLHttpRequest.  The beauty of this function is that a user script can make requests that *do not* use the same-origin policy, creating opportunities for powerful mashups.

### [[GM_worker]] <small>*(new in Scriptish!)*</small>

This function will provide a user script with a Worker, which is a separate thread where code is run in a safe and simple environment.

### unsafeWindow

This object provides access to the raw `window`, which is usually used to access functions defined on a page.
