So you've cloned Scriptish's repository, made your awesome changes, and want to build an .xpi file?   Then you will want to know how to use the `build.sh` file located in the root of the repository.

```console
$ sh build.sh amo
```

Will build a copy for [[AMO|http://addons.mozilla.org/]], without an [[updateURL|https://developer.mozilla.org/en/Install_Manifests#updateURL]] included in the `install.rdf`.

<br />

```console
$ sh build.sh
```

Will build a copy with the [[updateURL|https://developer.mozilla.org/en/Install_Manifests#updateURL]] specified in the `install.rdf`.  This option allows you to set a custom URL (https only) to check for add-on updates.