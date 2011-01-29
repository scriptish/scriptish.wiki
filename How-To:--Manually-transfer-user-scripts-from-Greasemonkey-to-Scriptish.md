I'm not sure when I'll get to the suggested [import feature](http://github.com/erikvold/scriptish/issues/issue/44), but until then you can manually transfer your user scripts from Greasemonkey to Scriptish without too much pain.  The hardest part will be transferring settings associated with your scripts.

## Step One: Move scripts to "scriptish_scripts" folder

[Find your profile folder](http://kb.mozillazine.org/Profile_folder).  If you have any user scripts installed for Greasemonkey you should see a folder named `gm_scripts`.  Create a copy of that folder and call it `scriptish_scripts`.  If you no longer wish to use Greasemonkey, simply rename the `gm_scripts` folder.  It is strongly recommended that you uninstall Greasemonkey and close Firefox before renaming the folder.

## (Optional) Step Two: Copy/Transfer settings

This step is the really painful part, especially for some scripts, so if you can live with your settings being reset skip these instructions.

1. Go to [about:config](about:config) and put `greasemonkey.scriptvals` into the filter bar
2. Copy each entry's Name, Value, and Type to a text file
3. For each name, replace `greasemonkey.scriptvals` with `extensions.scriptish.scriptvals`
4. Right-click in the [about:config](about:config) window and create a new String, Integer, or Boolean with the modified Name and Value pair

Also you can open `prefs.js` with your favorite plain-text editor and do step 3.
Namespace separator is `@` in scriptish and `/` in greasemonkey, thats why you need to replace it too.

<br />

***

## Alternative Method:  Symlinks

Another way to is to create a [symlink](http://en.wikipedia.org/wiki/Symbolic_link) to the folder `gm_scripts`, and call it `scriptish_scripts` (or visa versa).  Using this method, you will store all of your scripts, their resources, and settings in one folder, where they will be shared by Scriptish and Greasemonkey.

**Note:** This is not the recommended method, since Greasemonkey and Scriptish may differ in how the scripts, resources, and settings are saved.  Use at your own risk, and with only one add-on enabled at a time.