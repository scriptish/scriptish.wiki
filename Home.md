Welcome to the Scriptish wiki!

## About
Scriptish is a fork of Greasemonkey, which is a Firefox extension and the first user script engine.  Greasemonkey had long supported Firefox 1.5, and plenty of legacy code still existed.  Furthermore, Greasemonkey needed a complete reorganization, and plenty of new features.  But unfortunately, development of Greasemonkey is too slow.  This is why Scriptish forked off Greasemonkey.

## Features
* Everything [Greasemonkey](http://github.com/greasemonkey/greasemonkey) offers (which is actually useful)
* Supports Firefox, Seamonkey, and Fennec
* Supports the `@match` metadata specified by [Google Chrome](http://www.chromium.org/developers/design-documents/user-scripts)
* **New [[metadata @keys|Manual: Metadata Block]]**, such as: `@delay`, `@domain`, `@homepage`, `@contributionURL`, `@jsversion`,  `@noframes`, `@priority`, `@run-at`, `@screenshot`, `@updateURL`, `@css`, and many more.
* **Updating**: User scripts can be updated in Scriptish using `@updateURL`
* **New [[APIs|Manual:-API]]**, such as: [[GM_xpath]], [[GM_notification]], [[GM_unregisterMenuCommand]], [[GM_enableMenuCommand]], [[GM_disableMenuCommand]], [[GM_cryptoHash]], [[GM_generateUUID]], [[GM_safeHTMLParser]], and [[GM_setClipboard]]
* [**Performance**](/scriptish/scriptish/wiki/FAQ%3A-What-are-the-performance-benefits-over-using-GM%3F): A faster, cleaner code base which takes advantage of all that Firefox 4 has to offer
* [**Security**](/scriptish/scriptish/wiki/FAQ%3A-What-are-the-security-benefits-over-Greasemonkey%3F): Scriptish provides security features you won't find elsewhere.  For example Scriptish is not detectable by web sites, and [Greasemonkey is](http://scriptish.org/2011/09/02/how-to-detect-greasemonkey.html).
* **USO Integration**: Scriptish takes advantage of the [userscripts.org (USO)](http://userscripts.org/) API, integrating its metadata into the Add-ons Manager
* **Tests**: Code is written to test Scriptish

## Manual
* [[API|Manual:-API]]
* [[Metadata Block|Manual:-Metadata-Block]]
* [[Preferences|Manual:-Preferences]]

## Testing
* [[Running Tests|Running-Tests]]
* [[Writing Tests|Writing-Tests]]

## How-To
* [[Manually transfer user scripts from Greasemonkey to Scriptish|How-To:  Manually transfer user scripts from Greasemonkey to Scriptish]]
* [[Submit a bug, issue, or feature request|How-To:-Submit-a-bug,-issue,-or-feature-request]]
* [[Build an .xpi from source|How-To:  Build an .xpi from source]]
* [[Run Scriptish from source|How-To:  Run Scriptish from source]]
* [[Dealing with user script conflicts|How-To:-Deal-with-conflicting-user-scripts]]

## FAQ
* [[How does user script updating work?|FAQ: How does user script updating work?]]
* [[Why doesn't Scriptish use GM's "Execution Order" sorting?|FAQ: Why doesn't Scriptish use GM's "Execution Order" sorting?]]
* [[What are the performance benefits over using GM?|FAQ: What are the performance benefits over using GM?]]
* [[What are the security benefits over Greasemonkey?|FAQ: What are the security benefits over Greasemonkey?]]
* [[Reasons why a user script may not work on Scriptish|FAQ: Reasons why a user script may not work on Scriptish]]
* [[Does Scriptish pull updates from Greasemonkey?|FAQ: Does Scriptish pull updates from Greasemonkey?]]

## MISC

* [[Version History|Version-History]]

## Links

* [Website](http://scriptish.org)
* [Blog](http://scriptish.org/blog)
* [Addons.Mozilla.Org (AMO)](https://addons.mozilla.org/firefox/addon/scriptish)
* [Userscripts](http://userscripts.org)
* [Issues](http://scriptish.lighthouseapp.com/projects/83146-firefox-extension/)
* [Google Group](http://groups.google.com/group/scriptish)
