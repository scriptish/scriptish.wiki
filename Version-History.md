# Version History

## 0.1.1
* Correctly placing the Scriptish toolbar button ([#199](../../issues/issue/199))
* Corrected an issue with running scripts in frames ([#177](../../issues/issue/177))
* Providing a way to opt-out of HTTPS-only user script updating ([#242](../../issues/issue/242))
* Greatly reduced the number of config saves ([#247](../../issues/issue/247))
* Generating a log message when saving any file ([#249](../../issues/issue/249))
* Updated the Russian locale ([#257](../../issues/issue/257))
* `GM_setValue` now returns the value that was set ([#259](../../issues/issue/259))
* User scripts may now be installed from frames ([#267](../../issues/issue/267))
* Various improvements to the User Scripts tab in the Add-ons Manager ([#268](../../issues/issue/268), [#288](../../issues/issue/288))
* Using a new Scriptish icon created by Slowpoke ([#93](../../issues/issue/93))
* Generating a log message if a dependency URL is valid but the download fails ([#251](../../issues/issue/251))
* Remember a user script's auto update preference ([#272](../../issues/issue/272))
* Asynchronously reading and writing the config and blocklist files, and asynchronously reading modified user scripts ([#286](../../issues/issue/286))
* Fixed a bug where multiple config saves might overlap
* Prefixing all log messages with "[Scriptish]" ([#287](../../issues/issue/287))
* Sorting scripts alphabetically in the toolbar button menu ([#284](../../issues/issue/284))
* Fixed a bug where user script details were incorrectly saved in the config ([#295](../../issues/issue/295))
* Created an <a href="about:scriptish">about:scriptish</a> page, with a test suite at <a href="about:scriptish?test">about:scriptish?test</a> ([#293](../../issues/issue/293))
* Added `GM_enableMenuCommand` and `GM_disableMenuCommand` to the API ([#278](../../issues/issue/278))
* Added Mozmill tests ([#300](../../issues/issue/300))
* Fixed a bug where scripts targeting certain URLs (e.g. `about:blank`) were not running ([#318](../../issues/issue/318))
* Significant improvements to config file saving... now much more reliable ([#320](../../issues/issue/320))

## 0.1
* Use JavaScript Modules
* Supporting Seamonkey ([#52](../../issues/issue/52))
* Respect private mode ([#57](../../issues/issue/57))
* Auto generating homepage URLs for scripts downloaded from [[userscripts.org|http://userscripts.org]] or [[github.com|http://github.com]] ([#76](../../issues/issue/76), [#77](../../issues/issue/77), & [#85](../../issues/issue/85)).
* Implement GM_setClipboard ([#3](../../issues/issue/3))
* Implement GM_notification ([#37](../../issues/issue/37))
* Implement GM_worker ([#5](../../issues/issue/5))
* Use growl style notifications for user script installation notifications ([#36](../../issues/issue/36) & [#51](../../issues/issue/51))
* Support @icon ([#6](../../issues/issue/6))
* Support @screenshot ([#33](../../issues/issue/33))
* Toolbar menu-button replaces the status bar icon ([#72](../../issues/issue/72) & [#92](../../issues/issue/92))
* Localized for:
    * American English (en-US)
    * Japanese (ja-JP)
    * Russian (ru-RU)
