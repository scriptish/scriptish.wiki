This is a list of performance gains of Scriptish over Greasemonkey.

## General
1. **JavaScript Modules (JSM):**  There is only one instance of each helper object, which is shared between all windows.  This means Scriptish only loads code once, and only when needed.  Compare this behavior to Greasemonkey, which creates a helper object instance for an XPCOM component, and then again for each window.
2. **Error Handling:**  The code behind error handling has been greatly simplified.
3. **API Refinements:**  Various refinements have been made to the `GM_` API.  For example, `GM_registerMenuCommand` no longer attempts to run against iframes.
1. **Asynchronous file operations:** Scriptish writes the config and blocklist files asynchronously (i.e. off of the main thread), unlike Greasemonkey.  Scriptish also reads modified scripts asynchronously, improving browser responsiveness.
1. **Config stored as JSON**: JSON is faster to parse and create than XML, which is what Greasemonkey uses.
4. **No Add-ons Manager Proxy Scripts:** Scriptish uses one array of scripts, which is shared with the Add-ons Manager.  Greasemonkey, on the other hand, keeps an extra array of proxy scripts for the Add-ons Manager, requiring extra work to ensure the proxy objects are updated when a script is updated and vice versa.
5. **Goodbye Old Browsers:**  Code supporting old versions of Firefox (i.e. before Firefox 4) has been removed.  By simplifying the code base, performance gains have been achieved.
6. **Toolbar Button:**  Greasemonkey listens to every `DOMNodeInserted` or `DOMNodeRemoved` on every browser window in order to support its toolbar button.  Scriptish does not require such listeners due to its superior toolbar button implementation.
7. **"Enabled" Checking:**  Greasemonkey checks the value of its "enabled" preference whenever a page loads.  Scriptish, however, caches its "enabled" value, avoiding unnecessary lookups.

## Script Loading
1. Reduced, merged & cached `@include`/`@exclude` regular expressions (instead of being simply [memoizing](http://en.wikipedia.org/wiki/Memoization) them, which GM does).
1. Script contents are cached in memory after first use, greatly reducing the time required to inject user scripts.  This approach increases memory usage, and is therefore optional (see [[Manual: Preferences]]).
2. `GM_` API resources are not created until they are needed.
3. User scripts are not wrapped by default.
4. The code to utilize the Firebug console has been greatly reduced.
5. Scripts have greater control over when they load through the use of the `@run-at` and `@delay` [[metadata block|Manual:-Metadata-Block]] headers.

## Startup Performance
1. Scriptish does not use a start-up listener.  Greasemonkey, however, utilizes a start-up listener which has to load an instance of each of its XPCOM component helpers.
3. Conditional logic for Greasemonkey version changes has been removed.

## Add-ons Manager
1. Greasemonkey provides a "sort by execution order" option since it does not yet support `@run-at`, which renders such a feature useless.  In order to support this sorting feature they must execute a good deal of code to add menu items, add the sort by option, and perform various other tasks which are unnecessary in Scriptish.