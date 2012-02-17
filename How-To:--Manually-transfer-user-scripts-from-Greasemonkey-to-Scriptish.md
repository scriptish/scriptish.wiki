Until a better solution is created, you will have to manually transfer your user scripts from Greasemonkey to Scriptish.

The hardest part will be transferring settings associated with your scripts.

## Step One: Move scripts to "scriptish_scripts" folder

1. [Find your profile folder](http://kb.mozillazine.org/Profile_folder). You should see a folder named `gm_scripts`, containing all the user scripts installed that you had installed for Greasemonkey. 
2. If you have already installed Scriptish you'll also see a folder named `scriptish_scripts`. It's created automatically when you install Scriptish, containing two files (scriptish-blocklist.json & scriptish-config.json) a few bytes each. Delete the `scriptish-config.json` file and then copy the contents of the `gm_scripts` folder  into the `scriptish_scripts` folder. 
3. Otherwise (if there isn't a `scriptish_scripts` folder already), create a copy of the `gm_scripts` folder  and call it `scriptish_scripts`, or, if you no longer wish to use Greasemonkey, simply rename the `gm_scripts` folder.  

In any case, it is strongly recommended that you uninstall Greasemonkey and close Firefox before renaming the folder.
Also, it's crucial that you delete the `scriptish-config.json` (if it exists)
in order to be recreated for the added scripts the next time you launch Firefox,
otherwise the User Scripts list tab will appear empty.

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