# Version History

## 0.1.4 (coming soon!)
[Compare to previous version](https://github.com/erikvold/scriptish/compare/v0.1.3...master)

* Implement @contributionURL and @contributionAmount ([#221](/erikvold/scriptish/issues/221))
* Showing user scripts with updates in "Available Updates" ([#317](/erikvold/scriptish/issues/317))
* Made the "no scripts" text in toolbar button menu more descriptive ([#349](/erikvold/scriptish/issues/349))
* Improved performance by revamping Scriptish's internal RegExp functionality ([#386](/erikvold/scriptish/issues/386))
* Full support for the Web Console API (`console.log`, etc.)
* `GM_log` will now log to both the Web and Error consoles
* Improved efficiency through [lazy loading](http://en.wikipedia.org/wiki/Lazy_loading) of Scriptish internals and `GM_*` API functions
* Added `GM_xpath` ([#416](/erikvold/scriptish/issues/416))
* Temp fix for cases where `alert()` DNW see [bug 647727](https://bugzilla.mozilla.org/show_bug.cgi?id=647727) ([#422](/erikvold/scriptish/issues/422))

## 0.1.3
[Download](https://github.com/downloads/erikvold/scriptish/scriptish-0.1.3.xpi)

[Compare to previous version](https://github.com/erikvold/scriptish/compare/v0.1.2...v0.1.3)

* Fixed a bug with localizing certain Scriptish windows ([#387](/erikvold/scriptish/issues/387))
* Scriptish install and update notifications are now shown in a <a href="https://developer.mozilla.org/en/JavaScript_code_modules/PopupNotifications.jsm">pop-up notification</a> ([#253](/erikvold/scriptish/issues/253))
* Updated the Japanese and Swedish localizations

## 0.1.2
[Download](https://github.com/downloads/erikvold/scriptish/scriptish-0.1.2.xpi)

[Compare to previous version](https://github.com/erikvold/scriptish/compare/v0.1.1...v0.1.2)

* Improvements to config loading and saving ([#331](/erikvold/scriptish/issues/331), [#341](/erikvold/scriptish/issues/341))
* Improvements to the User Scripts Add-ons Manager tab ([#335](/erikvold/scriptish/issues/335), [#337](/erikvold/scriptish/issues/337), [#372](/erikvold/scriptish/issues/372))
* Added localizations for German, Brazilian Portuguese, Swedish, and Spanish ([#339](/erikvold/scriptish/issues/339), [#345](/erikvold/scriptish/issues/345))
* Significant improvements to the Scriptish Options and user script options menus ([#340](/erikvold/scriptish/issues/340), [#351](/erikvold/scriptish/issues/351), [#371](/erikvold/scriptish/issues/371), [#376](/erikvold/scriptish/issues/376))
* Added support for non-standard URI schemes ([#338](/erikvold/scriptish/issues/338))
* Added an option to disable all notification popups, using instead a log message ([#332](/erikvold/scriptish/issues/332))
* Scriptish's "about" option now loads <a href="about:scriptish">about:scriptish</a> ([#346](/erikvold/scriptish/issues/346))
* Added support for `ignoreRedirect`, `failOnRedirect`, and `redirectionLimit` to `GM_xmlhttpRequest`
* Added support for loading tabs in the background with `GM_openInTab` ([#347](/erikvold/scriptish/issues/347))
* Added a "Save As User Script" option to Scratchpad's File menu ([#359](/erikvold/scriptish/issues/359))
* Showing "Reinstall" in the User Script Installation if the user script is already installed ([#82](/erikvold/scriptish/issues/82))
* Supporting SeaMonkey up to beta 2.2
* Now synchronously loading the config to ensure consistent behavior ([#341](/erikvold/scriptish/issues/341))
* Improved performance when injecting user scripts ([#362](/erikvold/scriptish/issues/362))
* Improved Scriptish timer reliability ([#252](/erikvold/scriptish/issues/252))
* Added support for Firefox's Web Console ([#374](/erikvold/scriptish/issues/374), [#375](/erikvold/scriptish/issues/375))
* **Added caching of script and script dependency contents** ([#289](/erikvold/scriptish/issues/289))
* Greatly reduced the number of calls to the hard disk
* Various improvements to the "New User Script" window
* Added more tests to <a href="about:scriptish?test">about:scriptish?test</a> and the Mozmill suite

## 0.1.1
[Download](https://github.com/downloads/erikvold/scriptish/scriptish-0.1.1.xpi)

[Compare to previous version](https://github.com/erikvold/scriptish/compare/v0.1...v0.1.1)

* Correctly placing the Scriptish toolbar button ([#199](/erikvold/scriptish/issues/199))
* Corrected an issue with running scripts in frames ([#177](/erikvold/scriptish/issues/177))
* Providing a way to opt-out of HTTPS-only user script updating ([#242](/erikvold/scriptish/issues/242))
* Greatly reduced the number of config saves ([#247](/erikvold/scriptish/issues/247))
* Generating a log message when saving any file ([#249](/erikvold/scriptish/issues/249))
* Updated the Russian locale ([#257](/erikvold/scriptish/issues/257))
* `GM_setValue` now returns the value that was set ([#259](/erikvold/scriptish/issues/259))
* User scripts may now be installed from frames ([#267](/erikvold/scriptish/issues/267))
* Various improvements to the User Scripts tab in the Add-ons Manager ([#268](/erikvold/scriptish/issues/268), [#288](/erikvold/scriptish/issues/288))
* Using a new Scriptish icon created by Slowpoke ([#93](/erikvold/scriptish/issues/93))
* Generating a log message if a dependency URL is valid but the download fails ([#251](/erikvold/scriptish/issues/251))
* Remember a user script's auto update preference ([#272](/erikvold/scriptish/issues/272))
* Asynchronously reading and writing the config and blocklist files, and asynchronously reading modified user scripts ([#286](/erikvold/scriptish/issues/286))
* Fixed a bug where multiple config saves might overlap
* Prefixing all log messages with "[Scriptish]" ([#287](/erikvold/scriptish/issues/287))
* Sorting scripts alphabetically in the toolbar button menu ([#284](/erikvold/scriptish/issues/284))
* Fixed a bug where user script details were incorrectly saved in the config ([#295](/erikvold/scriptish/issues/295))
* Created an <a href="about:scriptish">about:scriptish</a> page, with a test suite at <a href="about:scriptish?test">about:scriptish?test</a> ([#293](/erikvold/scriptish/issues/293))
* Added `GM_enableMenuCommand` and `GM_disableMenuCommand` to the API ([#278](/erikvold/scriptish/issues/278))
* Added Mozmill tests ([#300](/erikvold/scriptish/issues/300))
* Fixed a bug where scripts targeting certain URLs (e.g. `about:blank`) were not running ([#318](/erikvold/scriptish/issues/318))
* Significant improvements to config file saving... now much more reliable ([#320](/erikvold/scriptish/issues/320))

## 0.1
[Download](https://github.com/downloads/erikvold/scriptish/scriptish-0.1.xpi)

* Use JavaScript Modules
* Supporting Seamonkey ([#52](/erikvold/scriptish/issues/52))
* Respect private mode ([#57](/erikvold/scriptish/issues/57))
* Auto generating homepage URLs for scripts downloaded from [[userscripts.org|http://userscripts.org]] or [[github.com|http://github.com]] ([#76](/erikvold/scriptish/issues/76), [#77](/erikvold/scriptish/issues/77), & [#85](/erikvold/scriptish/issues/85)).
* Implement `GM_setClipboard` ([#3](/erikvold/scriptish/issues/3))
* Implement `GM_notification` ([#37](/erikvold/scriptish/issues/37))
* Implement `GM_worker` ([#5](/erikvold/scriptish/issues/5))
* Use growl style notifications for user script installation notifications ([#36](/erikvold/scriptish/issues/36) & [#51](/erikvold/scriptish/issues/51))
* Support @icon ([#6](/erikvold/scriptish/issues/6))
* Support @screenshot ([#33](/erikvold/scriptish/issues/33))
* Toolbar menu-button replaces the status bar icon ([#72](/erikvold/scriptish/issues/72) & [#92](/erikvold/scriptish/issues/92))
* Localized for:
    * American English (en-US)
    * Japanese (ja-JP)
    * Russian (ru-RU)
