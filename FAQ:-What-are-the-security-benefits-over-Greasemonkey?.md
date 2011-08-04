## Stealth

Scriptish cannot be detected by website administrators.  Greasemonkey can, for example if one was to use the following: 

```javascript
if (Components.interfaces.gmIGreasemonkeyService) {
  alert("I smell a monkey!")
}
```

then they would be able to detect that their user is using Greasemonkey.  Since Greasemonkey can be detected, it is potentially easier for Web admins to identify you and take "anti-Greasemonkey" steps, such as disabling the effects or functionality of your scripts.

## Global Excludes and user defined @includes/@excludes for User Scripts

Scriptish introduced a global excludes list which allows users to exclude url patterns for all user scripts.

Scriptish also allows users to define their own @includes/@excludes for user scripts, which allows one to easily exclude a specific script from certain url patterns.

## @domain

Scriptish introduced the new `@domain` metadata header, which not only restricts the pages the user script itself can run on, but also the domains accessible from `GM_xmlhttpRequest`.  This provides users with a better understanding of which domains are actually used by a user script.

If necessary, users can edit the user script to either add or remove `@domain` entries.

## Blocklist

Scriptish provides users with a default blocklist, and the ability to create their own blocklists.

This blocklist is meant to be used to help protect users against known threats to their security.

## GM_safeHTMLParser

Allows one to create a DOM tree from a html string safely.
