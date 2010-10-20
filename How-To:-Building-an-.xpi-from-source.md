If you've cloned Scriptish's repository and want to build an .xpi file after some making some changes, then this page will explain how to use the `build.sh` file in the root of the repository.

```console
$ sh build.sh amo
```

Will build a copy for [[AMO|http://addons.mozilla.org/]], without any updateURL included in the `install.rdf`.

```console
$ sh build.sh
```

WIll build a copy with a updateURL.