So you've cloned Scriptish's repository, made your awesome changes, and want to test your changes without [[building an .xpi from source|How-To:  Build an .xpi from source]]?  Then you will want to make an extension proxy file.

You should read [[this link|https://developer.mozilla.org/en/Setting_up_extension_development_environment#Firefox_extension_proxy_file]] for complete instructions, but the basic steps are:

1. Find and open your [[profile folder|http://kb.mozillazine.org/Profile_folder]]
2. Open the `extensions` subfolder
3. Create a blank text file named `scriptish@erikvold.com`
4. Open the file and insert, **as the one and only line**, `path\to\your\scriptish\extension\`