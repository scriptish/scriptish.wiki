## Stealth

Scriptish cannot be detected by web site administrators, Greasemonkey can be. Because Greasemonkey can be detected, it can become easier to identify you and anti-Greasemonkey steps can be taken (attempts to disable the effects or functionality of known userscripts for example).

## @domain

Scriptish introduced a new header `@domain` which not only restricts the pages that the user script it self can run on, but also restricts the domains that can be used with `GM_xmlhttpRequest` by the script providing users with a better understanding of what domains are used by a user script.

Users can also edit the user script and add more `@domain`s or remove `@domain`s to their liking.

## Blocklist

Scriptish provides users with a default blocklist, and the ability to create their own blocklists.

This blocklist is meant to be used to help protect users against known threats to their security.
