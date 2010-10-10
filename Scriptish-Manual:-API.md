Scriptish provides a few API methods which provide extra functionality to user scripts, and they are listed here.

## Headers

### [[Metadata Block|Scriptish Manual: Metadata Block]]

Using a specially formatted block of JavaScript comments Scriptish is able to read metadata about a user script. This is used by a user script author to tell Scriptish information like who wrote/contributed to the user script, when they did, the conditions under which the script should be used, the license, name, description, id, where it's dependencies are, etc.

## Constants

### GM_updatingEnabled

Always equal to `true`, check if this exists to see if your user script engine supports @updateURL.

## Values

### GM_deleteValue

This function will remove a user script preference.

### GM_getValue

This function will retrieve a user script preference.

### GM_listValues

This function will return a list of a user script's preferences.

### GM_setValue

This function will set a a user script preference.

## Resources

Resources are included with the @resource metadata key.

### GM_getResourceText

This function will return the plain text content of a @resource.

### GM_getResourceURL

This function will return the contents of the @resource as a data: URL.

### [[GM_worker]]

This function will provide a user script with a Worker, which is a separate thread where code is run in a safe and simple environment.

## Chrome

### [[GM_log]]

This function sends messages to the Error Console.

### [[GM_notification]]

This function sends a Growl style notification/message to the user.

### [[GM_openInTab]]

This function opens a url in a new tab.

### [[GM_registerMenuCommand]]

This function will add a menu item to the Scriptish statusbar menu which runs a provided command when clicked.

### [[GM_setClipboard]]

This function will save data to the clipboard.

### GM_xmlhttpRequest

This function is a cross-origin version of XMLHttpRequest. The beauty of this function is that a user script can make requests that *do not* use the same-origin policy, which allows user scripts to create powerful mashups.

## Common Taks

### [[GM_addStyle]]

This function takes a string of CSS and adds it the page.

### unsafeWindow

This object provides access to the raw `window`, which is usually used to access functions defined on a page.
