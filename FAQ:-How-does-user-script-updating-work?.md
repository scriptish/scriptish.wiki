## User script versioning

User scripts should specify their versions using the [Toolkit version format](https://developer.mozilla.org/en/Toolkit_version_format) and the `@version` metadata header. Here are some examples:

2.0
1.0b1
3.0pre1
5.0.1.2

## User script update checking

Scriptish will periodically, and upon a user's request, check for updates to installed user scripts with their updateURL, this url can be specified by the author with a `@updateURL` metadata header, or the user can optional choose to use the associated downloadURL (recorded when the user installs a script, if they are not in private mode) as a scripts updateURL when there is not updateURL provided.

When a update check is performed the new `@version` is compared to the old `@version` and if the new `@version` is greater than the old `@version` then an update will be performed.

## UI

Scriptish integrates with the Firefox 4 add-on manager, and so update experience will be identical to updating add-ons.

## Securing Updates

Because AMO requires that updates be handled securely, as add-on updates are handled, Scriptish must only allow updates over https urls with valid ssl certificates, or provide a update signing procedure. The latter will come but has not been implemented yet, and so Scriptish can only offer the former method for user script updates at this time.

## GM_updatingEnabled

Because other user script engines have not supported user script updating, user script authors have in the past had to implement their own update code, this lead to many problems ranging from ununified user experience to bringing down USO due to poorly written update code which ping USO until it was crippled.

So if you are a user script author that has implemented their own updating code, then you should check that `GM_updatingEnabled` exists and that it is equal to `true`, because if it is then you will know that the user script engine being used provides updates for user scripts and you don't have to, so you can disable your update code.