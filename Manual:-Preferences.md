This page details Scriptish's options, including those which are not included in the Scriptish Options window.

## Main

### `Boolean` extensions.scriptish.enabledSchemes.http

Allows Scriptish to run user scripts against content using the `http:`/`https:` scheme.

The default value for `extensions.scriptish.enabledSchemes.http` is `true`.

<br/>

### `Boolean` extensions.scriptish.enabledSchemes.ftp  <small>*(new in Scriptish!)*</small>

Allows Scriptish to run user scripts against content using the `ftp:` scheme.

The default value for `extensions.scriptish.enabledSchemes.ftp` is `true`.

<br/>

### `Boolean` extensions.scriptish.enabledSchemes.data  <small>*(new in Scriptish!)*</small>

Allows Scriptish to run user scripts against content using the `data:` scheme.

The default value for `extensions.scriptish.enabledSchemes.data` is `true`.

<br/>

### `String` extensions.scriptish.editor

An absolute path to a text editor.  Used when the user wishes to edit a user script.

The default value for `extensions.scriptish.editor` is an empty string.

<br/>

### `Boolean` extensions.scriptish.uninstallPreferences

If this preference is set to `true` any preferences associated with a user script with be erased when the script is uninstalled. If the value is set to `false` the script's associated preferences will be retained.

The default value for `extensions.scriptish.uninstallPreferences` is `true`.

<br/>

### `Boolean` extensions.scriptish.useDownloadURLForUpdateURL  <small>*(new in Scriptish!)*</small>

If this preference is set to `true` Scriptish will use the stored download URL (which is not stored if you installed the user script whilst in private mode) for updates when an `@updateURL` is not provided.  If an `@updateURL` is provided, even if it's a bad URL, the download URL will not be used.  If the value is set to `false` the download URL is never used as the update URL.

The default value for `extensions.scriptish.useDownloadURLForUpdateURL` is `false`.

<br/>

## User Interface

### `Boolean` extensions.scriptish.enableNotifications  <small>*(new in Scriptish!)*</small>

If this preference is set to `true` Scriptish will redirect all Scriptish and user script popup and [sliding](/scriptish/scriptish/wiki/GM_notification) notifications to the Error Console.

The default value for `extensions.scriptish.enableNotifications` is `false`.

<br/>

### `Boolean` extensions.scriptish.enableCopyDownloadURL  <small>*(new in Scriptish!)*</small>

If this preference is set to `true` a "Copy Download URL" context menu command will be available for user scripts in the Add-on Manager.  If the value is set to `false`, or if a particular script was installed while in Private Browsing mode, the command will not be available.

The default value for `extensions.scriptish.enableCopyDownloadURL` is `false`.

<br/>

### `Boolean` extensions.scriptish.useDefaultLocale  <small>*(new in Scriptish!)*</small>

If this preference is set to `true` Scriptish's default locale, English (en-US), will be used throughout Scriptish's user interface regardless of the locale used by the browser.  If the preference is set to `false` Scriptish will use the locale specified by the browser (assuming Scriptish has been translated for that locale).

The default value for `extensions.scriptish.useDefaultLocale` is `false`.

<br/>

## Advanced

These preferences are intended for advanced users, and might negatively impact performance and/or security.

### `Boolean` extensions.scriptish.cache.enabled  <small>*(new in Scriptish!)*</small>

If this preference is set to `true` Scriptish will cache user scripts and their dependencies in memory, resulting in greatly-reduced load times on subsequent uses.  If this preference is set to `false` Scriptish will load user scripts and their dependencies from disk each time they are required.

The default value for `extensions.scriptish.cache.enabled` is `true`.

<br/>

### `Boolean` extensions.scriptish.enabledSchemes.file

Allows Scriptish to run user scripts against content using the `file:` scheme.

The default value for `extensions.scriptish.enabledSchemes.file` is `false`.

<br/>

### `Boolean` extensions.scriptish.enabledSchemes.chrome  <small>*(new in Scriptish!)*</small>

Allows Scriptish to run user scripts against content using the `chrome:` scheme.

The default value for `extensions.scriptish.enabledSchemes.chrome` is `false`.

<br/>

### `Boolean` extensions.scriptish.enabledSchemes.unmht

Allows Scriptish to run user scripts against content using the `unmht:` scheme.

The default value for `extensions.scriptish.enabledSchemes.unmht` is `false`.

<br/>

### `Boolean` extensions.scriptish.enabledSchemes.about

Allows Scriptish to run user scripts against content using the `about:` scheme.

The default value for `extensions.scriptish.enabledSchemes.about` is `false`.

**Note:** `about:blank` is always greaseable.

<br/>

### `Boolean` extensions.scriptish.logChrome

If this preference is set to `true` Scriptish will send all internal debugging messages to the [[console]].

The default value for `extensions.scriptish.logChrome` is `false`.

<br/>

### `Boolean` extensions.scriptish.logToErrorConsole  <small>*(new in Scriptish!)*</small>

If this preference is set to `true` Scriptish will send `GM_log` messages to the [Error Console](https://developer.mozilla.org/en/error_console) as well as the standard [[console]].

The default value for `extensions.scriptish.logToErrorConsole` is `true`.

<br/>

### `Boolean` extensions.scriptish.update.requireSecured  <small>*(new in Scriptish!)*</small>

If this preference is set to `true` Scriptish will require user scripts to update using HTTPS.  Users might set this to `false` if the update source does not support HTTPS.

The default value for `extensions.scriptish.requireSecured` is `true`.

<br/>

### `Boolean` extensions.scriptish.update.requireBuiltInCerts  <small>*(new in Scriptish!)*</small>

If this preference is set to `true` (and secure updates are required) Scriptish will block updates where the update source's SSL certificate can't be validated by the browser.

The default value for `extensions.scriptish.requireBuiltInCerts` is `true`.

<br/>

## "Hidden"/Developer

These preferences are not shown in Scriptish Options, and are intended for _very_ advanced users.  Use at your own risk.

### `Boolean` extensions.scriptish.enableScriptRefreshing

Each time a page is loaded Scriptish checks the last-modified timestamp to determine whether a script has been modified.  If a user script has been modified, its [[metadata block|Manual:-Metadata-Block]] is parsed to see if the script should be used.

Checking the last-modified timestamp of user scripts is typically very fast, however poor performance is possible on slow or highly-fragmented drives.  If you don't plan to modify any of your scripts, or if you are willing to flip this setting whenever you make changes, you will gain some performance benefits by setting `extensions.scriptish.enableScriptRefreshing` to `false`.

The default value for `extensions.scriptish.enableScriptRefreshing` is `false`.

<br/>

### `Boolean` extensions.scriptish.optimizingRegexpMerge  <small>*(new in Scriptish!)*</small>

If the preference is set to `true` Scriptish will attempt to merge internal regular expressions (e.g. user script `@include`s), potentially resulting in improved performance and resource utilization.

The default value for `extensions.scriptish.optimizingRegexpMerge` is `false`.

<br/>

### `Boolean` extensions.scriptish.config.prettyPrint.enabled  <small>*(new in Scriptish!)*</small>

This preference determines whether Scriptish's config file ("scriptish-config.json") is written in "pretty" fashion, with proper indentation and line returns.  Although enabling this preference improves readability, it also increases the file size.

The default value for `extensions.scriptish.config.prettyPrint.enabled` is `false`.

<br/>

### `Boolean` extensions.scriptish.enabledSchemes.*  <small>*(new in Scriptish!)*</small>

Scriptish allows users to add to the list of [URI schemes](http://en.wikipedia.org/wiki/URI_scheme) on which user scripts can run.

To add support for a custom scheme, go to [about:config](about:config) and create a `Boolean` preference with the following format: `extensions.scriptish.enabledSchemes.*`, replacing `*` with the scheme.

If the preference is set to `true` Scriptish will attempt to run user scripts against that scheme's content.

The default value for all schemes is `false`, with the exception of `data`, `ftp` and `http` (which includes `https`).

Here are some example preference names:

```
extensions.scriptish.enabledSchemes.foo // enables matching content using the "foo:" scheme
extensions.scriptish.enabledSchemes.bar // enables matching content using the "foo:" scheme
```

<br/>

### `Boolean` extensions.scriptish.blocklist.enabled  <small>*(new in Scriptish!)*</small>

This preference determines whether or not Scriptish will use a blocklist from the location specified in `extensions.scriptish.blocklist.url`.

The default value for `extensions.scriptish.blocklist.enabled` is `true`.

<br/>

### `Integer` extensions.scriptish.blocklist.interval  <small>*(new in Scriptish!)*</small>

This preference determines how often, in seconds, Scriptish will retrieve a blocklist from the server specified in `extensions.scriptish.blocklist.url`.

The default value for `extensions.scriptish.blocklist.interval` is `86400` seconds, which is 24 hours.

<br/>

### `String` extensions.scriptish.blocklist.url  <small>*(new in Scriptish!)*</small>

This preference specifies the URL from which the blocklist is retrieved.

The default value for `extensions.scriptish.blocklist.enabled` is `https://github.com/scriptish/scriptish/raw/master/blocklist.json`.

<br/>

### `Integer` extensions.scriptish.update.uso.interval  <small>*(new in Scriptish!)*</small>

This preference determines how often, in seconds, Scriptish will attempt to retrieve new user script metadata from [userscripts.org](http://userscripts.org), which is parsed to show a script's current rating, reviews, etc.

The default value for `extensions.scriptish.blocklist.interval` is `86400` seconds, which is 24 hours.