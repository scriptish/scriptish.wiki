# Version History

## 0.1.6 (coming soon!)

[Compare to previous version](https://github.com/scriptish/scriptish/compare/v0.1.5...master)

## 0.1.5

[Download](https://github.com/downloads/scriptish/scriptish/scriptish-0.1.5.xpi)

[Compare to previous version](https://github.com/scriptish/scriptish/compare/v0.1.4...v0.1.5)

* Supporting [Firefox for mobile](http://www.mozilla.org/mobile/) (a.k.a. Fennec) ([#164](/scriptish/scriptish/issues/164))
* Web developers can no longer detect Scriptish by changing the location of a window ([#469](/scriptish/scriptish/issues/469))
* User script file names are limited to 60 chars ([#470](/scriptish/scriptish/issues/470))
* The "Show Script Source" link will now reuse the original ".user.js" source tab, rather than creating a new one ([#494](/scriptish/scriptish/issues/494))
* The Scratchpad "Save As User Script" command is now compatible with the new Orion editor ([#495](/scriptish/scriptish/issues/495))
* If available, users will be prompted to use Scratchpad as the user script editor.  This can be changed through Scriptish Options ([#479](/scriptish/scriptish/issues/479), [#497](/scriptish/scriptish/issues/497))
* Users will now be prompted for a new editor when `extensions.scriptish.editor` is invalid (previously threw an error) ([#485](/scriptish/scriptish/issues/485))
* Added the `extensions.scriptish.config.prettyPrint.enabled` preference ([#473](/scriptish/scriptish/issues/473))
* Fixed a bug with the user includes/excludes dialog ([#481](/scriptish/scriptish/issues/481))
* Added a `GM_notification` fallback for OSX when Growl is not installed ([#484](/scriptish/scriptish/issues/484))
* The [metadata key](/scriptish/scriptish/wiki/Manual%3A-Metadata-Block) `@noframes` is no longer ignored if a value is set ([#496](/scriptish/scriptish/issues/496))
* Now _really_ adding "zh-TW" (previously omitted from chrome.manifest)
* Lazy-loading in more places to improve efficiency
* Added an optional `node` argument to `GM_addStyle` to specify where the style will be injected ([#502](/scriptish/scriptish/issues/502))
* Improved Error Console messages for script and resource downloading ([#528](/scriptish/scriptish/issues/528))
* Fixed a bug where the New User Script dialog would remain open after creating a script ([#533](/scriptish/scriptish/issues/533))


## 0.1.4

[Download](https://github.com/downloads/scriptish/scriptish/scriptish-0.1.4.xpi)

[Compare to previous version](https://github.com/scriptish/scriptish/compare/v0.1.3...v0.1.4)

* Fixed bugs where user scripts did not appear in the Add-ons Manager ([#411](/scriptish/scriptish/issues/411), [#413](/scriptish/scriptish/issues/413))
* Added support for installing user scripts through the Add-ons Manager ([#421](/scriptish/scriptish/issues/421))
* User scripts with updates now appear in the Add-on Manager's "Available Updates" section ([#317](/scriptish/scriptish/issues/317))
* Added "zh-CN" (Simplified Chinese) and "zh-TW" (Traditional Chinese) translations
* Now plays well with AutoPager ([#281](/scriptish/scriptish/issues/281))
* The Scriptish icon now displays a badge showing the number of user scripts running ([#436](/scriptish/scriptish/issues/436))
* A user script's "Automatic Updates" preference (set through the Add-ons Manager) is now persisted across updates
* Made the "no scripts" text in the toolbar button menu more descriptive ([#349](/scriptish/scriptish/issues/349))
* Implemented `@contributionURL`, `@contributionAmount`, and `@developer` ([#215](/scriptish/scriptish/issues/215), [#221](/scriptish/scriptish/issues/221))
* Added the `extensions.scriptish.optimizingRegexpMerge` preference to control optimization of RegExps used in Scriptish.  Refer to [[Manual: Preferences]] for more details. ([#386](/scriptish/scriptish/issues/386))
* Now only logging Scriptish messages if the "Log non-critical extension messages to the Error Console" option is enabled ([#440](/scriptish/scriptish/issues/440))
* Full support for the Web Console API (`console.log`, etc.)
* `GM_log` will now log to both the Web and Error consoles
* `GM_openInTab` now respects the `browser.tabs.insertRelatedAfterCurrent` preference ([#423](/scriptish/scriptish/issues/423))
* Cookies are now passed to the source website during user script installations and updates ([#445](/scriptish/scriptish/issues/445))
* Improved efficiency through [lazy loading](http://en.wikipedia.org/wiki/Lazy_loading) of Scriptish internals and `GM_*` API functions
* Improved performance by only parsing a user script's header when metadata is needed
* Improved Scriptish's method to write files
* Added [[GM_xpath]] ([#416](/scriptish/scriptish/issues/416))
* The `method` property of the object passed to `GM_xmlhttpRequest` is now optional, and defaults to "GET".
* Implemented a temporary fix for cases where `alert()` does not work.  See [bug 647727](https://bugzilla.mozilla.org/show_bug.cgi?id=647727). ([#422](/scriptish/scriptish/issues/422))
* `GM_setClipboard` now supports type `html` ([#462](/scriptish/scriptish/issues/462))
* No longer including the test suite in builds released to [AMO](https://addons.mozilla.org) ([#443](/scriptish/scriptish/issues/443))
* Improved popup notification behavior ([#391](/scriptish/scriptish/issues/391))
* Consistent with other add-on types, disabled user scripts no longer display an Options button in the Add-ons Manager ([#434](/scriptish/scriptish/issues/434))
* Various improvements to the "New User Script" window
* Various improvements to the "Scriptish Options" windows ([#432](/scriptish/scriptish/issues/432), [#439](/scriptish/scriptish/issues/439), and more)
* Various additions and improvements to existing localizations

## 0.1.3
[Download](https://github.com/downloads/scriptish/scriptish/scriptish-0.1.3.xpi)

[Compare to previous version](https://github.com/scriptish/scriptish/compare/v0.1.2...v0.1.3)

* Fixed a bug with localizing certain Scriptish windows ([#387](/scriptish/scriptish/issues/387))
* Scriptish install and update notifications are now shown in a <a href="https://developer.mozilla.org/en/JavaScript_code_modules/PopupNotifications.jsm">pop-up notification</a> ([#253](/scriptish/scriptish/issues/253))
* Updated the Japanese and Swedish localizations

## 0.1.2
[Download](https://github.com/downloads/scriptish/scriptish/scriptish-0.1.2.xpi)

[Compare to previous version](https://github.com/scriptish/scriptish/compare/v0.1.1...v0.1.2)

* Improvements to config loading and saving ([#331](/scriptish/scriptish/issues/331), [#341](/scriptish/scriptish/issues/341))
* Improvements to the User Scripts Add-ons Manager tab ([#335](/scriptish/scriptish/issues/335), [#337](/scriptish/scriptish/issues/337), [#372](/scriptish/scriptish/issues/372))
* Added localizations for German, Brazilian Portuguese, Swedish, and Spanish ([#339](/scriptish/scriptish/issues/339), [#345](/scriptish/scriptish/issues/345))
* Significant improvements to the Scriptish Options and user script options menus ([#340](/scriptish/scriptish/issues/340), [#351](/scriptish/scriptish/issues/351), [#371](/scriptish/scriptish/issues/371), [#376](/scriptish/scriptish/issues/376))
* Added support for non-standard URI schemes ([#338](/scriptish/scriptish/issues/338))
* Added an option to disable all notification popups, using instead a log message ([#332](/scriptish/scriptish/issues/332))
* Scriptish's "about" option now loads <a href="about:scriptish">about:scriptish</a> ([#346](/scriptish/scriptish/issues/346))
* Added support for `ignoreRedirect`, `failOnRedirect`, and `redirectionLimit` to `GM_xmlhttpRequest`
* Added support for loading tabs in the background with `GM_openInTab` ([#347](/scriptish/scriptish/issues/347))
* Added a "Save As User Script" option to Scratchpad's File menu ([#359](/scriptish/scriptish/issues/359))
* Showing "Reinstall" in the User Script Installation if the user script is already installed ([#82](/scriptish/scriptish/issues/82))
* Supporting SeaMonkey up to beta 2.2
* Now synchronously loading the config to ensure consistent behavior ([#341](/scriptish/scriptish/issues/341))
* Improved performance when injecting user scripts ([#362](/scriptish/scriptish/issues/362))
* Improved Scriptish timer reliability ([#252](/scriptish/scriptish/issues/252))
* Added support for Firefox's Web Console ([#374](/scriptish/scriptish/issues/374), [#375](/scriptish/scriptish/issues/375))
* **Added caching of script and script dependency contents** ([#289](/scriptish/scriptish/issues/289))
* Greatly reduced the number of calls to the hard disk
* Various improvements to the "New User Script" window
* Added more tests to <a href="about:scriptish?test">about:scriptish?test</a> and the Mozmill suite

## 0.1.1
[Download](https://github.com/downloads/scriptish/scriptish/scriptish-0.1.1.xpi)

[Compare to previous version](https://github.com/scriptish/scriptish/compare/v0.1...v0.1.1)

* Correctly placing the Scriptish toolbar button ([#199](/scriptish/scriptish/issues/199))
* Corrected an issue with running scripts in frames ([#177](/scriptish/scriptish/issues/177))
* Providing a way to opt-out of HTTPS-only user script updating ([#242](/scriptish/scriptish/issues/242))
* Greatly reduced the number of config saves ([#247](/scriptish/scriptish/issues/247))
* Generating a log message when saving any file ([#249](/scriptish/scriptish/issues/249))
* Updated the Russian locale ([#257](/scriptish/scriptish/issues/257))
* `GM_setValue` now returns the value that was set ([#259](/scriptish/scriptish/issues/259))
* User scripts may now be installed from frames ([#267](/scriptish/scriptish/issues/267))
* Various improvements to the User Scripts tab in the Add-ons Manager ([#268](/scriptish/scriptish/issues/268), [#288](/scriptish/scriptish/issues/288))
* Using a new Scriptish icon created by Slowpoke ([#93](/scriptish/scriptish/issues/93))
* Generating a log message if a dependency URL is valid but the download fails ([#251](/scriptish/scriptish/issues/251))
* Remember a user script's auto update preference ([#272](/scriptish/scriptish/issues/272))
* Asynchronously reading and writing the config and blocklist files, and asynchronously reading modified user scripts ([#286](/scriptish/scriptish/issues/286))
* Fixed a bug where multiple config saves might overlap
* Prefixing all log messages with "[Scriptish]" ([#287](/scriptish/scriptish/issues/287))
* Sorting scripts alphabetically in the toolbar button menu ([#284](/scriptish/scriptish/issues/284))
* Fixed a bug where user script details were incorrectly saved in the config ([#295](/scriptish/scriptish/issues/295))
* Created an <a href="about:scriptish">about:scriptish</a> page, with a test suite at <a href="about:scriptish?test">about:scriptish?test</a> ([#293](/scriptish/scriptish/issues/293))
* Added `GM_enableMenuCommand` and `GM_disableMenuCommand` to the API ([#278](/scriptish/scriptish/issues/278))
* Added Mozmill tests ([#300](/scriptish/scriptish/issues/300))
* Fixed a bug where scripts targeting certain URLs (e.g. `about:blank`) were not running ([#318](/scriptish/scriptish/issues/318))
* Significant improvements to config file saving... now much more reliable ([#320](/scriptish/scriptish/issues/320))

## 0.1
[Download](https://github.com/downloads/scriptish/scriptish/scriptish-0.1.xpi)

* Use JavaScript Modules
* Supporting Seamonkey ([#52](/scriptish/scriptish/issues/52))
* Respect private mode ([#57](/scriptish/scriptish/issues/57))
* Auto generating homepage URLs for scripts downloaded from [[userscripts.org|http://userscripts.org]] or [[github.com|http://github.com]] ([#76](/scriptish/scriptish/issues/76), [#77](/scriptish/scriptish/issues/77), & [#85](/scriptish/scriptish/issues/85)).
* Implement `GM_setClipboard` ([#3](/scriptish/scriptish/issues/3))
* Implement `GM_notification` ([#37](/scriptish/scriptish/issues/37))
* Implement `GM_worker` ([#5](/scriptish/scriptish/issues/5))
* Use growl style notifications for user script installation notifications ([#36](/scriptish/scriptish/issues/36) & [#51](/scriptish/scriptish/issues/51))
* Support @icon ([#6](/scriptish/scriptish/issues/6))
* Support @screenshot ([#33](/scriptish/scriptish/issues/33))
* Toolbar menu-button replaces the status bar icon ([#72](/scriptish/scriptish/issues/72) & [#92](/scriptish/scriptish/issues/92))
* Localized for:
    * American English (en-US)
    * Japanese (ja-JP)
    * Russian (ru-RU)
