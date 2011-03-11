This is a list of performance gains of Scriptish over Greasemonkey.

## General
1. JSM, there is only one instance of all helper objects, for all windows, only loading code when needed; instead of loading a helper object instance for a XPCOM component and one for every window like GM does.
2. Error handling code is greatly reduced.
3. GM_registerMenuCommand does nothing for iframed content.
4. Conditional logic for FF < 4 is gone.

## Script loading
1. Cached regular expressions (instead of memoized regular expressions).
2. GM_API resources are not created until they are first requested.
3. Scripts are not wrapped by default.
4. The getFirebugConsole code is greatly reduced.
5. Scripts have greater control over when they load with `@run-at` and `@delay`

## Startup Performance
1. No startup listener; GM has a startup listener which loaders an instance of all of its helpers in to its XPCOM component.
2. Smaller extension.
3. Conditional logic for GM version changes is gone.