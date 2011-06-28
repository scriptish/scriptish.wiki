## User Preferences

Scriptish has a number of user preferences used to control add-on behavior.  All of these preferences may be found through [about:config](about:config), with some available in Scriptish's "Options" window.

### `Boolean` extensions.scriptish.cache.enabled

If this preference is set to `true` Scriptish will cache user scripts and their dependencies in memory, resulting in greatly-reduced load times on subsequent uses.  If this preference is set to `false` Scriptish will load user scripts and their dependencies from disk each time they are required.

The default value for `extensions.scriptish.cache.enabled` is `true`.

<br />

### `Boolean` extensions.scriptish.enableScriptRefreshing

Each time a page is loaded Scriptish checks the last-modified timestamp to determine whether a script has been modified.  If a user script has been modified, its [[metadata block|Manual:-Metadata-Block]] is parsed to see if the script should be used.

Checking the last-modified timestamp of user scripts is typically very fast, however poor performance is possible on slow or highly-fragmented drives.  If you don't plan to modify any of your scripts, or if you are willing to flip this setting whenever you make changes, you will gain some performance benefits by setting `extensions.scriptish.enableScriptRefreshing` to `false`.

The default value for `extensions.scriptish.enableScriptRefreshing` is `true`.

<br />

### `Boolean` extensions.scriptish.uninstallPreferences

If this preference is set to `true` any preferences associated with a user script with be erased when the script is uninstalled. If the value is set to `false` the script's associated preferences will be retained.

The default value for `extensions.scriptish.uninstallPreferences` is `true`.

<br />

### `Boolean` extensions.scriptish.useDefaultLocale

If this preference is set to `true` Scriptish's default locale, English (en-US), will be used throughout Scriptish's user interface regardless of the locale used by the browser.  If the preference is set to `false` Scriptish will use the locale specified by the browser (assuming Scriptish has been translated for that locale).

The default value for `extensions.scriptish.useDefaultLocale` is `false`.

<br />

### `Boolean` extensions.scriptish.useDownloadURLForUpdateURL

If this preference is set to `true` Scriptish will use the stored download URL (which is not stored if you installed the user script whilst in private mode) for updates when an @updateURL is not provided.  If an @updateURL is provided, even if it's a bad URL, the download URL will not be used.  If the value is set to `false` the download URL is never used as the update URL.

The default value for `extensions.scriptish.useDownloadURLForUpdateURL` is `false`.

<br />

### `Boolean` extensions.scriptish.enableCopyDownloadURL

If this preference is set to `true` a "Copy Download URL" context menu command will be available for user scripts in the Add-on Manager.  If the value is set to `false`, or if a particular script was installed while in Private Browsing mode, the command will not be available.

The default value for `extensions.scriptish.enableCopyDownloadURL` is `false`.

<br />

### `Boolean` extensions.scriptish.aboutIsGreaseable

If this preference is set to `true` Scriptish will try to run user scripts on `about:*` pages.

The default value for `extensions.scriptish.aboutIsGreaseable` is `false`.

**Note:** `about:blank` is always greaseable.

<br />

### `Boolean` extensions.scriptish.\*IsGreaseable  <small>*(new in Scriptish!)*</small>

Scriptish allows users to add to the list of [URI schemes](http://en.wikipedia.org/wiki/URI_scheme) on which user scripts can run.

To add support for a custom scheme, go to [about:config](about:config) and create a `Boolean` preference with the following format: `extensions.scriptish.*IsGreaseable`, replacing `*` with the scheme.

If the preference is set to `true` Scriptish will attempt to run user scripts against that scheme's content.  The default value for all schemes is `false`, with the exception of: `http`, `https`, `ftp`, and `data`.

Here are some examples:

```
extensions.scriptish.fileIsGreaseable // not recommended!
extensions.scriptish.chromeIsGreaseable // not recommended!
extensions.scriptish.unmhtIsGreaseable
```

**Note:** `http`, `https`, `ftp`, and `data` schemes are always "greaseable".  If you'd like the option to disable any of those schemes added in a future Scriptish release, please [make an issue](/erikvold/scriptish/issues).

<br />

## Blocklist Preferences

The preferences below allow users to change the blocklist url, change the interval between blocklist fetches, and even disable the blocklist.

<br />

### `Boolean` extensions.scriptish.blocklist.enabled

This preference determines whether or not Scriptish will use a blocklist from the location specified in `extensions.scriptish.blocklist.url`.

The default value for `extensions.scriptish.blocklist.enabled` is `true`.

<br />

### `Integer` extensions.scriptish.blocklist.interval

This preference determines how often, in seconds, Scriptish will retrieve a blocklist from the server specified in `extensions.scriptish.blocklist.url`.

The default value for `extensions.scriptish.blocklist.interval` is `86400` seconds, which is 24 hours.

<br />

### `String` extensions.scriptish.blocklist.url

This preference specifies the URL from which the blocklist is retrieved. 

The default value for `extensions.scriptish.blocklist.enabled` is `https://github.com/erikvold/scriptish/raw/master/blocklist.json`.

<br />

## Developer Preferences

The preferences below are only useful if you are working on Scriptish's source.

<br />

### `Boolean` extensions.scriptish.logChrome

If this preference is set to `true` Scriptish will send all `Scriptish_log()` debugging messages found in the source to the error console.

This setting does not exist by default, you have to create it.