Welcome to the Scriptish wiki!

## About
Scriptish is a fork of Greasemonkey, which was the first Firefox extension to allow users to modify webpages with user scripts.  Greasemonkey had long supported Firefox 1.5, and recently decided to raise the minimum supported version of Firefox to 3.0.  Plenty of legacy code still exists, however, and it has reached the point where Greasemonkey needs a complete reorganization.  But unfortunately, development of Greasemonkey is incredibly slow for bug fixes, let alone code base refactoring or the addition of features.  This is why I decided to fork Greasemonkey and start something new.

## Features
* Everything [Greasemonkey](http://github.com/greasemonkey/greasemonkey) offers (which is actually useful)
* Supports Firefox, Seamonkey, and Fennec
* Supports the `@match` metadata specified by [Google Chrome](http://www.chromium.org/developers/design-documents/user-scripts)
* **New [[metadata @keys|Manual: Metadata Block]]**, such as: `@delay`, `@domain`, `@homepage`, `@contributionURL`, `@jsversion`,  `@noframes`, `@priority`, `@run-at`, `@screenshot`, `@updateURL`, and many more.
* **Updating**: User scripts can be updated in Scriptish using `@updateURL`
* **New [[APIs|Manual:-API]]**, such as: [[GM_xpath]], [[GM_notification]], [[GM_unregisterMenuCommand]], [[GM_enableMenuCommand]], [[GM_disableMenuCommand]], [[GM_cryptoHash]], [[GM_generateUUID]], [[GM_safeHTMLParser]], and [[GM_setClipboard]]
* [**Performance**](/scriptish/scriptish/wiki/FAQ%3A-What-are-the-performance-benefits-over-using-GM%3F): A faster, cleaner code base which takes advantage of all that Firefox 4 has to offer
* [**Security**](/scriptish/scriptish/wiki/FAQ%3A-What-are-the-security-benefits-over-Greasemonkey%3F): Scriptish provides security features you won't find elsewhere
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
