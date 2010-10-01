I'm not sure when I'll get to the suggested [import feature](http://github.com/erikvold/scriptish/issues/issue/44), but until I do you can manually transfer your user scripts from Greasemonkey to Scriptish without too much pain, the hardest part is transferring settings associated with your scripts.

## Step One: Move Scripts to "scriptish_scripts" folder

[Find your profile folder](http://kb.mozillazine.org/Profile_folder), inside of it you should see a folder named `gm_scripts` if you have any user scripts installed for Greasemonkey, now create a copy of that folder and use the name `scriptish_scripts` for the copy (or simply rename `gm_scripts` if you don't want to use Greasemonkey any longer, but I suggest uninstalling Greasemonkey first and making sure that Firefox is closed before renaming this folder).

## (Optional) Step Two: Copy/Transfer settings

This step is the really painful part, especially for some scripts, so if you can live with your settings being reset then I suggest skipping this step.

In order to transfer your user scripts settings however, go to [about:config](about:config) and put `greasemonkey.scriptvals` into the filter bar. You'll need to copy that name/value pair but replacing `greasemonkey.scriptvals` with `extensions.scriptish.scriptvals` in the name.