# Version History

## 0.1.4 (coming soon!)

## 0.1.3

## 0.1.2

## 0.1.1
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
* Use JavaScript Modules
* Supporting Seamonkey ([#52](/erikvold/scriptish/issues/52))
* Respect private mode ([#57](/erikvold/scriptish/issues/57))
* Auto generating homepage URLs for scripts downloaded from [[userscripts.org|http://userscripts.org]] or [[github.com|http://github.com]] ([#76](/erikvold/scriptish/issues/76), [#77](/erikvold/scriptish/issues/77), & [#85](/erikvold/scriptish/issues/85)).
* Implement GM_setClipboard ([#3](/erikvold/scriptish/issues/3))
* Implement GM_notification ([#37](/erikvold/scriptish/issues/37))
* Implement GM_worker ([#5](/erikvold/scriptish/issues/5))
* Use growl style notifications for user script installation notifications ([#36](/erikvold/scriptish/issues/36) & [#51](/erikvold/scriptish/issues/51))
* Support @icon ([#6](/erikvold/scriptish/issues/6))
* Support @screenshot ([#33](/erikvold/scriptish/issues/33))
* Toolbar menu-button replaces the status bar icon ([#72](/erikvold/scriptish/issues/72) & [#92](/erikvold/scriptish/issues/92))
* Localized for:
    * American English (en-US)
    * Japanese (ja-JP)
    * Russian (ru-RU)
