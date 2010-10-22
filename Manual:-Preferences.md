Scriptish has a number of user preferences, all of which can be discovered and changed in [[about:config|about:config]], and some of which can be changed from Scriptish's "options"/"preferences" window.

## User Preferences
### `Boolean` extensions.scriptish.enableScriptRefreshing

Scriptish checks the last modified time of each user script, every page load, to see the script was modified since it was last checked. If a user script is changed, then the script's metadata header information is re-parsed before checking to see if the script should be used on the page.

Checking the last modified time of user scripts is very fast, but on slow HDs or highly fragmented drives, this may be slow. Also if you don't plan on modifying any of your scripts, or you're willing to flip this setting whenever you are going to make changes, then you will gain some performance benefits by setting `extensions.scriptish.enableScriptRefreshing` to `false`.

The default value for `extensions.scriptish.enableScriptRefreshing` is `true`.

### `Boolean` extensions.scriptish.uninstallPreferences

If this preference's value is set to `true` then any preferences associated with a user script with be erased when the script is uninstalled. If the value is set to `false` then the script's associated preferences will be retained.

The default value for `extensions.scriptish.uninstallPreferences` is `true`.

### `Boolean` extensions.scriptish.useDefaultLocale

If this preference's value is set to `true` then Scriptish's default locale, which is English, will be used throughout Scriptish's user interface, regardless of what locale Firefox is using. If the preference is set to `false` then Scriptish will behave normally and use the same locale as Firefox (assuming Scriptish has been translated for the locale).

The default value for `extensions.scriptish.useDefaultLocale` is `false`.

### `Boolean` extensions.scriptish.useDownloadURLForUpdateURL

If this preference's value is set to `true` then Scriptish will use the stored download URL (which is not stored if you installed the user script whilst in private mode) for updates when there is no @updateURL provide. If a @updateURL is provided, even if it's a bad URL, then the download URL will not be used regardless. If the value is set to `false` then the download URL is not used as the update URL, ever.

The default value for `extensions.scriptish.useDownloadURLForUpdateURL` is `false`.

### `Boolean` extensions.scriptish.aboutIsGreaseable

If this preference's value is set to `true` then Scriptish will try to run user scripts on `about:*` pages.

The default value for `extensions.scriptish.aboutIsGreaseable` is `false`.

### `Boolean` extensions.scriptish.fileIsGreaseable

If this preference's value is set to `true` then Scriptish will try to run user scripts on `file:*` pages.

The default value for `extensions.scriptish.fileIsGreaseable` is `false`.

### `Boolean` extensions.scriptish.unmhtIsGreaseable

If this preference's value is set to `true` then Scriptish will try to run user scripts on `unmht:*` pages.

The default value for `extensions.scriptish.unmhtIsGreaseable` is `false`.

## Developer Preferences
