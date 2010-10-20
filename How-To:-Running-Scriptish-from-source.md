If you've cloned the repository to your local machine and want to run Scriptish on a Firefox/Seamonkey profile, from source, instead of [[Building an .xpi from source|How-To: Building an .xpi from source]], in order to test of changes you've made for example, then you will want to [[make an extension proxy file|https://developer.mozilla.org/en/Setting_up_extension_development_environment#Firefox_extension_proxy_file]] to point to the location which you have stored the git clone of the repository.

Read [[this link|https://developer.mozilla.org/en/Setting_up_extension_development_environment#Firefox_extension_proxy_file]] for complete instructions, but you basically need to:

* Find your profile's directory on the file system
* open the sub `extensions` folder
* create a blank text file named: `scriptish@erikvold.com`
* open the file and insert as the one and only line for the text file: `path\to\scriptish`