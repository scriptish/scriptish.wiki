This document describes the JavaScript style for the Scriptish Firefox extension.

## Whitespace

* Indent blocks with two spaces. No tabs. Thus, blocks should be indented as:
```javascript
if (dlmgrWindow) {
  dlmgrWindow.focus();
} else {
  dlmgr.open(window, null);
}
```
* Lines should be no longer than 80 characters.
* When breaking statements across multiple lines, continuation lines should be indented by four spaces (not to align with something on the previous lines). For any "block" (function arguments, object literal contents, etc) the contents should all be on the following indented line, not following the opening brace. Or, bad:
```javascript
compMgr.registerFactoryLocation(CID,
                                CLASSNAME,
                                CONTRACTID,
                                fileSpec,
                                location,
                                type);
```
Bad:
```javascript
compMgr.registerFactoryLocation(CID, CLASSNAME, CONTRACTID, fileSpec,
    location, type);
```
Good:
```javascript
compMgr.registerFactoryLocation(
    CID, CLASSNAME, CONTRACTID, fileSpec, location, type);
```
* Surround binary operators with single spaces.
* Put a single space after keywords (if, for, etc).
* Files should contain exactly one newline at the end.
* Lines should have no trailing whitespace.