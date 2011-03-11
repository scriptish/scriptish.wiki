This is a list of performance gains of Scriptish over Greasemonkey.

## General
1. JSM (only one instance for all windows, only loading code when needed.)
2. only one evalInSandbox call per script
3. Conditional logic for FF < 4 is gone

## Script loading
1. cached regular expressions
2. GM_API resources are not created until they are first requested
3. Scripts are not wrapped

## Startup Performance
1. No startup listener
2. Smaller extension
3. Conditional logic for GM version changes is gone