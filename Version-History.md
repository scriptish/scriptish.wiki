# Version History

## 0.1.12 (coming soon!)

[Compare to previous version](https://github.com/scriptish/scriptish/compare/v0.1.11...master)

* #94 Supporting Per-Window Private Browsing
* #13 Implementing `@grant`
* #80 Automatically generating a new script id when creating new scripts.
* #70 Implementing `@css`
* #125 Implementing `@downloadURL`
* #129 When a new script is installed the door hanger notification will take you to the userscript's detail page, instead of the userscripts management page.
* #134 Adding the Toolbar button to the nav-bar by default now.
* #113 Inverting the Toolbar button's menu for nav-bar placement.

## 0.1.11

[Compare to previous version](https://github.com/scriptish/scriptish/compare/v0.1.10...v0.1.11)

* Right-clicks on the Scriptish icon will no longer be blocked/handled
* Middle-clicks on the Scriptish icon will open the User Scripts manager
* Fixes for icon glitching

## 0.1.10

[Compare to previous version](https://github.com/scriptish/scriptish/compare/v0.1.9...v0.1.10)

* Properly handle redirects in script dependencies
* Clicking the Scriptish icon will now always open the menu
* Fixes for use of the Add-on SDK


## 0.1.9

[Compare to previous version](https://github.com/scriptish/scriptish/compare/v0.1.8...v0.1.9)

* Added [[GM_watchValue]] and [[GM_unwatchValue]]
* [[GM_setClipboard]] now supports the image type
* Using sandboxPrototype to construct sandboxes for compatibility with new Firefox versions
* Added `makePrivate` option for [[GM_xmlhttpRequest]]
* Not recording download URLs in Private Browsing mode
* Fixed about:scriptish author parsing
* No longer supporting Firefox 14 and below
* Localization updates


## 0.1.8

[Download](https://github.com/downloads/scriptish/scriptish/scriptish-0.1.8.xpi)

[Compare to previous version](https://github.com/scriptish/scriptish/compare/v0.1.7...v0.1.8)

* No longer supporting the old Fennec.  Native Fennec support is coming!
* Links changed to the [Github issues tracker](https://github.com/scriptish/scriptish/issues)
* Updates to support Firefox 16+ (`GM_xmlhttpRequest`, `GM_log`, etc.)
* Opt-in synchronization of Scriptish preferences (via [Firefox Sync](http://www.mozilla.org/mobile/sync/))
* Doing additional cleanup of resources (zombie compartments)
* Userscripts created via "New User Script" will now be created as UTF-8.  This fixes non-ASCII characters not showing up properly in a newly-created userscript.
* Added `onprogress` support for [GM_xmlhttpRequest](/scriptish/scriptish/wiki/GM_xmlhttpRequest)
* Added the `BaseURL` argument to [GM_safeHTMLParser](/scriptish/scriptish/wiki/GM_safeHTMLParser)
* Localization updates
* Various minor bug fixes

## 0.1.7

[Download](https://github.com/downloads/scriptish/scriptish/scriptish-0.1.7.xpi)

[Compare to previous version](https://github.com/scriptish/scriptish/compare/v0.1.6...v0.1.7)

* Bug fixes
* Using sandbox names

## 0.1.6

[Download](https://github.com/downloads/scriptish/scriptish/scriptish-0.1.6.xpi)

[Compare to previous version](https://github.com/scriptish/scriptish/compare/v0.1.5...v0.1.6)

* Memory Leak fix for GM_registerMenuCommand

## 0.1.5

[Download](https://github.com/downloads/scriptish/scriptish/scriptish-0.1.5.xpi)

[Compare to previous version](https://github.com/scriptish/scriptish/compare/v0.1.4...v0.1.5)

* Supporting [Firefox for mobile](http://www.mozilla.org/mobile/) (a.k.a. Fennec) ([#164](http://scriptish.lighthouseapp.com/projects/83146/tickets/164))
* Web developers can no longer detect Scriptish by changing the location of a window ([#469](http://scriptish.lighthouseapp.com/projects/83146/tickets/469))
* User script file names are limited to 60 chars ([#470](http://scriptish.lighthouseapp.com/projects/83146/tickets/470))
* The "Show Script Source" link will now reuse the original ".user.js" source tab, rather than creating a new one ([#494](http://scriptish.lighthouseapp.com/projects/83146/tickets/494))
* The Scratchpad "Save As User Script" command is now compatible with the new Orion editor ([#495](http://scriptish.lighthouseapp.com/projects/83146/tickets/495))
* If available, users will be prompted to use Scratchpad as the user script editor.  This can be changed through Scriptish Options ([#479](http://scriptish.lighthouseapp.com/projects/83146/tickets/479), [#497](http://scriptish.lighthouseapp.com/projects/83146/tickets/497))
* Users will now be prompted for a new editor when `extensions.scriptish.editor` is invalid (previously threw an error) ([#485](http://scriptish.lighthouseapp.com/projects/83146/tickets/485))
* Added the `extensions.scriptish.config.prettyPrint.enabled` preference ([#473](http://scriptish.lighthouseapp.com/projects/83146/tickets/473))
* Fixed a bug with the user includes/excludes dialog ([#481](http://scriptish.lighthouseapp.com/projects/83146/tickets/481))
* Added a `GM_notification` fallback for OSX when Growl is not installed ([#484](http://scriptish.lighthouseapp.com/projects/83146/tickets/484))
* The [metadata key](/scriptish/scriptish/wiki/Manual%3A-Metadata-Block) `@noframes` is no longer ignored if a value is set ([#496](http://scriptish.lighthouseapp.com/projects/83146/tickets/496))
* Now _really_ adding "zh-TW" (previously omitted from chrome.manifest)
* Lazy-loading in more places to improve efficiency
* Added an optional `node` argument to `GM_addStyle` to specify where the style will be injected ([#502](http://scriptish.lighthouseapp.com/projects/83146/tickets/502))
* Improved Error Console messages for script and resource downloading ([#528](http://scriptish.lighthouseapp.com/projects/83146/tickets/528))
* Fixed a bug where the New User Script dialog would remain open after creating a script ([#533](http://scriptish.lighthouseapp.com/projects/83146/tickets/533))


## 0.1.4

[Download](https://github.com/downloads/scriptish/scriptish/scriptish-0.1.4.xpi)

[Compare to previous version](https://github.com/scriptish/scriptish/compare/v0.1.3...v0.1.4)

* Fixed bugs where user scripts did not appear in the Add-ons Manager ([#411](http://scriptish.lighthouseapp.com/projects/83146/tickets/411), [#413](http://scriptish.lighthouseapp.com/projects/83146/tickets/413))
* Added support for installing user scripts through the Add-ons Manager ([#421](http://scriptish.lighthouseapp.com/projects/83146/tickets/421))
* User scripts with updates now appear in the Add-on Manager's "Available Updates" section ([#317](http://scriptish.lighthouseapp.com/projects/83146/tickets/317))
* Added "zh-CN" (Simplified Chinese) and "zh-TW" (Traditional Chinese) translations
* Now plays well with AutoPager ([#281](http://scriptish.lighthouseapp.com/projects/83146/tickets/281))
* The Scriptish icon now displays a badge showing the number of user scripts running ([#436](http://scriptish.lighthouseapp.com/projects/83146/tickets/436))
* A user script's "Automatic Updates" preference (set through the Add-ons Manager) is now persisted across updates
* Made the "no scripts" text in the toolbar button menu more descriptive ([#349](http://scriptish.lighthouseapp.com/projects/83146/tickets/349))
* Implemented `@contributionURL`, `@contributionAmount`, and `@developer` ([#215](http://scriptish.lighthouseapp.com/projects/83146/tickets/215), [#221](http://scriptish.lighthouseapp.com/projects/83146/tickets/221))
* Added the `extensions.scriptish.optimizingRegexpMerge` preference to control optimization of RegExps used in Scriptish.  Refer to [[Manual: Preferences]] for more details. ([#386](http://scriptish.lighthouseapp.com/projects/83146/tickets/386))
* Now only logging Scriptish messages if the "Log non-critical extension messages to the Error Console" option is enabled ([#440](http://scriptish.lighthouseapp.com/projects/83146/tickets/440))
* Full support for the Web Console API (`console.log`, etc.)
* `GM_log` will now log to both the Web and Error consoles
* `GM_openInTab` now respects the `browser.tabs.insertRelatedAfterCurrent` preference ([#423](http://scriptish.lighthouseapp.com/projects/83146/tickets/423))
* Cookies are now passed to the source website during user script installations and updates ([#445](http://scriptish.lighthouseapp.com/projects/83146/tickets/445))
* Improved efficiency through [lazy loading](http://en.wikipedia.org/wiki/Lazy_loading) of Scriptish internals and `GM_*` API functions
* Improved performance by only parsing a user script's header when metadata is needed
* Improved Scriptish's method to write files
* Added [[GM_xpath]] ([#416](http://scriptish.lighthouseapp.com/projects/83146/tickets/416))
* The `method` property of the object passed to `GM_xmlhttpRequest` is now optional, and defaults to "GET".
* Implemented a temporary fix for cases where `alert()` does not work.  See [bug 647727](https://bugzilla.mozilla.org/show_bug.cgi?id=647727). ([#422](http://scriptish.lighthouseapp.com/projects/83146/tickets/422))
* `GM_setClipboard` now supports type `html` ([#462](http://scriptish.lighthouseapp.com/projects/83146/tickets/462))
* No longer including the test suite in builds released to [AMO](https://addons.mozilla.org) ([#443](http://scriptish.lighthouseapp.com/projects/83146/tickets/443))
* Improved popup notification behavior ([#391](http://scriptish.lighthouseapp.com/projects/83146/tickets/391))
* Consistent with other add-on types, disabled user scripts no longer display an Options button in the Add-ons Manager ([#434](http://scriptish.lighthouseapp.com/projects/83146/tickets/434))
* Various improvements to the "New User Script" window
* Various improvements to the "Scriptish Options" windows ([#432](http://scriptish.lighthouseapp.com/projects/83146/tickets/432), [#439](http://scriptish.lighthouseapp.com/projects/83146/tickets/439), and more)
* Various additions and improvements to existing localizations

## 0.1.3
[Download](https://github.com/downloads/scriptish/scriptish/scriptish-0.1.3.xpi)

[Compare to previous version](https://github.com/scriptish/scriptish/compare/v0.1.2...v0.1.3)

* Fixed a bug with localizing certain Scriptish windows ([#387](http://scriptish.lighthouseapp.com/projects/83146/tickets/387))
* Scriptish install and update notifications are now shown in a <a href="https://developer.mozilla.org/en/JavaScript_code_modules/PopupNotifications.jsm">pop-up notification</a> ([#253](http://scriptish.lighthouseapp.com/projects/83146/tickets/253))
* Updated the Japanese and Swedish localizations

## 0.1.2
[Download](https://github.com/downloads/scriptish/scriptish/scriptish-0.1.2.xpi)

[Compare to previous version](https://github.com/scriptish/scriptish/compare/v0.1.1...v0.1.2)

* Improvements to config loading and saving ([#331](http://scriptish.lighthouseapp.com/projects/83146/tickets/331), [#341](http://scriptish.lighthouseapp.com/projects/83146/tickets/341))
* Improvements to the User Scripts Add-ons Manager tab ([#335](http://scriptish.lighthouseapp.com/projects/83146/tickets/335), [#337](http://scriptish.lighthouseapp.com/projects/83146/tickets/337), [#372](http://scriptish.lighthouseapp.com/projects/83146/tickets/372))
* Added localizations for German, Brazilian Portuguese, Swedish, and Spanish ([#339](http://scriptish.lighthouseapp.com/projects/83146/tickets/339), [#345](http://scriptish.lighthouseapp.com/projects/83146/tickets/345))
* Significant improvements to the Scriptish Options and user script options menus ([#340](http://scriptish.lighthouseapp.com/projects/83146/tickets/340), [#351](http://scriptish.lighthouseapp.com/projects/83146/tickets/351), [#371](http://scriptish.lighthouseapp.com/projects/83146/tickets/371), [#376](http://scriptish.lighthouseapp.com/projects/83146/tickets/376))
* Added support for non-standard URI schemes ([#338](http://scriptish.lighthouseapp.com/projects/83146/tickets/338))
* Added an option to disable all notification popups, using instead a log message ([#332](http://scriptish.lighthouseapp.com/projects/83146/tickets/332))
* Scriptish's "about" option now loads <a href="about:scriptish">about:scriptish</a> ([#346](http://scriptish.lighthouseapp.com/projects/83146/tickets/346))
* Added support for `ignoreRedirect`, `failOnRedirect`, and `redirectionLimit` to `GM_xmlhttpRequest`
* Added support for loading tabs in the background with `GM_openInTab` ([#347](http://scriptish.lighthouseapp.com/projects/83146/tickets/347))
* Added a "Save As User Script" option to Scratchpad's File menu ([#359](http://scriptish.lighthouseapp.com/projects/83146/tickets/359))
* Showing "Reinstall" in the User Script Installation if the user script is already installed ([#82](http://scriptish.lighthouseapp.com/projects/83146/tickets/82))
* Supporting SeaMonkey up to beta 2.2
* Now synchronously loading the config to ensure consistent behavior ([#341](http://scriptish.lighthouseapp.com/projects/83146/tickets/341))
* Improved performance when injecting user scripts ([#362](http://scriptish.lighthouseapp.com/projects/83146/tickets/362))
* Improved Scriptish timer reliability ([#252](http://scriptish.lighthouseapp.com/projects/83146/tickets/252))
* Added support for Firefox's Web Console ([#374](http://scriptish.lighthouseapp.com/projects/83146/tickets/374), [#375](http://scriptish.lighthouseapp.com/projects/83146/tickets/375))
* **Added caching of script and script dependency contents** ([#289](http://scriptish.lighthouseapp.com/projects/83146/tickets/289))
* Greatly reduced the number of calls to the hard disk
* Various improvements to the "New User Script" window
* Added more tests to <a href="about:scriptish?test">about:scriptish?test</a> and the Mozmill suite

## 0.1.1
[Download](https://github.com/downloads/scriptish/scriptish/scriptish-0.1.1.xpi)

[Compare to previous version](https://github.com/scriptish/scriptish/compare/v0.1...v0.1.1)

* Correctly placing the Scriptish toolbar button ([#199](http://scriptish.lighthouseapp.com/projects/83146/tickets/199))
* Corrected an issue with running scripts in frames ([#177](http://scriptish.lighthouseapp.com/projects/83146/tickets/177))
* Providing a way to opt-out of HTTPS-only user script updating ([#242](http://scriptish.lighthouseapp.com/projects/83146/tickets/242))
* Greatly reduced the number of config saves ([#247](http://scriptish.lighthouseapp.com/projects/83146/tickets/247))
* Generating a log message when saving any file ([#249](http://scriptish.lighthouseapp.com/projects/83146/tickets/249))
* Updated the Russian locale ([#257](http://scriptish.lighthouseapp.com/projects/83146/tickets/257))
* `GM_setValue` now returns the value that was set ([#259](http://scriptish.lighthouseapp.com/projects/83146/tickets/259))
* User scripts may now be installed from frames ([#267](http://scriptish.lighthouseapp.com/projects/83146/tickets/267))
* Various improvements to the User Scripts tab in the Add-ons Manager ([#268](http://scriptish.lighthouseapp.com/projects/83146/tickets/268), [#288](http://scriptish.lighthouseapp.com/projects/83146/tickets/288))
* Using a new Scriptish icon created by Slowpoke ([#93](http://scriptish.lighthouseapp.com/projects/83146/tickets/93))
* Generating a log message if a dependency URL is valid but the download fails ([#251](http://scriptish.lighthouseapp.com/projects/83146/tickets/251))
* Remember a user script's auto update preference ([#272](http://scriptish.lighthouseapp.com/projects/83146/tickets/272))
* Asynchronously reading and writing the config and blocklist files, and asynchronously reading modified user scripts ([#286](http://scriptish.lighthouseapp.com/projects/83146/tickets/286))
* Fixed a bug where multiple config saves might overlap
* Prefixing all log messages with "[Scriptish]" ([#287](http://scriptish.lighthouseapp.com/projects/83146/tickets/287))
* Sorting scripts alphabetically in the toolbar button menu ([#284](http://scriptish.lighthouseapp.com/projects/83146/tickets/284))
* Fixed a bug where user script details were incorrectly saved in the config ([#295](http://scriptish.lighthouseapp.com/projects/83146/tickets/295))
* Created an <a href="about:scriptish">about:scriptish</a> page, with a test suite at <a href="about:scriptish?test">about:scriptish?test</a> ([#293](http://scriptish.lighthouseapp.com/projects/83146/tickets/293))
* Added `GM_enableMenuCommand` and `GM_disableMenuCommand` to the API ([#278](http://scriptish.lighthouseapp.com/projects/83146/tickets/278))
* Added Mozmill tests ([#300](http://scriptish.lighthouseapp.com/projects/83146/tickets/300))
* Fixed a bug where scripts targeting certain URLs (e.g. `about:blank`) were not running ([#318](http://scriptish.lighthouseapp.com/projects/83146/tickets/318))
* Significant improvements to config file saving... now much more reliable ([#320](http://scriptish.lighthouseapp.com/projects/83146/tickets/320))

## 0.1
[Download](https://github.com/downloads/scriptish/scriptish/scriptish-0.1.xpi)

* Use JavaScript Modules
* Supporting Seamonkey ([#52](http://scriptish.lighthouseapp.com/projects/83146/tickets/52))
* Respect private mode ([#57](http://scriptish.lighthouseapp.com/projects/83146/tickets/57))
* Auto generating homepage URLs for scripts downloaded from [[userscripts.org|http://userscripts.org]] or [[github.com|http://github.com]] ([#76](http://scriptish.lighthouseapp.com/projects/83146/tickets/76), [#77](http://scriptish.lighthouseapp.com/projects/83146/tickets/77), & [#85](http://scriptish.lighthouseapp.com/projects/83146/tickets/85)).
* Implement `GM_setClipboard` ([#3](http://scriptish.lighthouseapp.com/projects/83146/tickets/3))
* Implement `GM_notification` ([#37](http://scriptish.lighthouseapp.com/projects/83146/tickets/37))
* Implement `GM_worker` ([#5](http://scriptish.lighthouseapp.com/projects/83146/tickets/5))
* Use growl style notifications for user script installation notifications ([#36](http://scriptish.lighthouseapp.com/projects/83146/tickets/36) & [#51](http://scriptish.lighthouseapp.com/projects/83146/tickets/51))
* Support @icon ([#6](http://scriptish.lighthouseapp.com/projects/83146/tickets/6))
* Support @screenshot ([#33](http://scriptish.lighthouseapp.com/projects/83146/tickets/33))
* Toolbar menu-button replaces the status bar icon ([#72](http://scriptish.lighthouseapp.com/projects/83146/tickets/72) & [#92](http://scriptish.lighthouseapp.com/projects/83146/tickets/92))
* Localized for:
    * American English (en-US)
    * Japanese (ja-JP)
    * Russian (ru-RU)
