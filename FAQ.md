## Contents

* **Intro**
  * [I want to share some feedback!](#contact-feedback-support)
  * [What is new in this version?](#what-is-new-in-this-version)
* **New users**
  * [What is the "Stylus" extension and how does it work?](#what-is-the-stylus-extension-and-how-does-it-work)
  * [What are the main differences and improvements over the original Stylish add-on?](#what-are-the-main-differences-and-improvements-over-the-original-stylish-add-on)
  * [How can I export my user styles from Stylish for Firefox to Stylus?](#how-can-i-export-my-user-styles-from-stylish-for-firefox-to-stylus)
* **Issues**
  * [Why doesn't my favorite style work in Firefox 57+?](#why-doesnt-my-favorite-style-work-in-firefox-57)
  * [Why doesn't my favorite style work in Firefox 61+?](#why-doesnt-my-favorite-style-work-in-firefox-61)
  * [Why doesn't my style that loads external CSS files work?](#why-doesnt-my-style-that-loads-external-css-files-work)
  * [Why did all my styles disappear?](#why-did-all-my-styles-disappear)
  * [Where are my styles stored?](#where-are-my-styles-stored)
  * [Why is inline search or UserStyles.org broken?](#why-is-inline-search-or-userstylesorg-broken)
* **How to**
  * [How do I install Stylus from GitHub?](#how-do-i-install-stylus-from-github)
  * [How do I maintain my local changes?](#how-do-i-maintain-my-local-changes)
  * [What is the easiest way to duplicate a style (locally)?](#what-is-the-easiest-way-to-duplicate-a-style)

## Contact, Feedback, Support

See [[Stylus Wiki Home|home#stylus]].

## What is new in this version?

* Short change [[Log]] saved in wiki pages.
* Short change log [on AMO](https://addons.mozilla.org/firefox/addon/styl-us/versions/) ![external link](https://user-images.githubusercontent.com/136959/44433186-de548e80-a56a-11e8-8947-d3331bd6d7a1.png)
* Short change log [on add0n.com](https://add0n.com/stylus.html#log-container) ![external link](https://user-images.githubusercontent.com/136959/44433186-de548e80-a56a-11e8-8947-d3331bd6d7a1.png)
* Full change log [in commit history](https://github.com/openstyles/stylus/commits/master)

## What is the “Stylus” extension and how does it work?

Stylus is a userstyles editor and manager based on the source code of Stylish version 1.5.2. Our objective is to maintain and improve upon the original author's version, while becoming more privacy oriented and remaining more user-friendly for style creators.

Stylus injects its own CSS into targeted pages and therefore makes you able to override the present design of a webpage. If you [know CSS](https://learn.freecodecamp.org/responsive-web-design/basic-css) ![external link](https://user-images.githubusercontent.com/136959/44433186-de548e80-a56a-11e8-8947-d3331bd6d7a1.png), you can [write your own styles](https://github.com/openstyles/stylus/wiki/Writing-styles). Alternatively you can just install styles by other authors from [userstyles.org](https://userstyles.org) ![external link](https://user-images.githubusercontent.com/136959/44433186-de548e80-a56a-11e8-8947-d3331bd6d7a1.png) (USO). You can search for styles for the current site on USO from [within the Stylus extension](https://github.com/openstyles/stylus/wiki/Popup#interface).

## What are the main differences and improvements over the original Stylish add-on?

1. Any and all analytics, telemetry, and data-collection have been removed completely. We'd rather not know what you're up to.
2. A backup feature, compatible with the one recently introduced in Stylish. To transfer your database, simply [export from Stylish and import to Stylus](#how-can-i-export-my-user-styles-from-stylish-for-firefox-to-stylus).
3. An automatic update feature for installed styles. You can now set your own interval for all installed styles to automatically update on their own, silently in the background.
4. CodeMirror and CSSLint have been updated to their latest versions, respectively. Many false positive editor warnings and errors have been improved via the update, and we've added a few extra exceptions for some other common false positives.
5. Support for handy [shortcuts in the popup](https://github.com/openstyles/stylus/wiki/Popup#keyboard-shortcuts) in addition to the global shortcuts (open popup, open manager, disable/enable all styles) also working in Firefox.
6. A new icon state, which indicates when all styles are globally disabled.
7. Stylus supports the installation of UserCSS styles (see [[Docs|UserCSS]]):
   * These files will have a `.user.css` or `.user.styl` extension.
   * These files can be hosted anywhere &ndash; GitHub repo or gist, GitLab, Bitbucket or a personal server.
   * UserCSS allows using preprocessors like LESS or STYLUS or even using an external editor.
   * UserCSS supports user-customizable variables which can be live-switched.

## How can I export my user styles from Stylish for Firefox to Stylus?

### Stylish 3.0.1 or higher

Use the built-in backup function (just the same as in Chrome and Opera).<br>
The backup file you get from Stylish has no filname-extension, so when using Stylus' import function (in the styles manager), make sure to select `All files (*.*)` instead of `*.json` in the dropdown-menu. Otherwise the desired file won't appear for choice.

You can also just drag and drop the backup file into Stylus management page. See the more detailed, [illustrated instructions](https://discourse.mozilla.org/t/stylish-to-stylus-migration-how-to-help/29903) ![external link](https://user-images.githubusercontent.com/136959/44433186-de548e80-a56a-11e8-8947-d3331bd6d7a1.png).

### Before Stylish 3.0.1
Before version 3.0.1, Stylish add-on for Firefox does not support exporting. If you've already updated, your styles are *not* lost. There are two workarounds:

1. All Firefox versions (including 57+)

    If you've ever used Stylish before version 2.1.1, then your styles still remain in a file `stylish.sqlite` in your [Firefox user profile](https://support.mozilla.org/en-US/kb/profiles-where-firefox-stores-user-data#w_how-do-i-find-my-profile) ![external link](https://user-images.githubusercontent.com/136959/44433186-de548e80-a56a-11e8-8947-d3331bd6d7a1.png), no matter if you deleted or updated Stylish.

    Use the [User Style Extractor](https://www.jeffersonscher.com/res/stylishextract.html) ![external link](https://user-images.githubusercontent.com/136959/44433186-de548e80-a56a-11e8-8947-d3331bd6d7a1.png) to convert the `stylish.sqlite` to JSON format. For this, drag and drop the `stylish.sqlite` into the grey field and click `All styles`.<br>
    The file you get can then be imported to Stylus (in styles manager). Don't forget to search for style updates afterwards.

2. Only for Firefox version 38.0a1 to 56.0

    You can use the following experimental extension to generate a Stylus compatible JSON file:
      * Download [this .xpi](https://github.com/openstyles/firefox-stylish-export/raw/master/stylish-export.xpi).
      * Open `about:debugging` in a browser tab (just enter it in the address bar).
      * In that tab, point "Load as temporary add-on" to the downloaded .xpi file.
      * Wait for a while until all your styles are converted.

    On successful conversion you will get a JSON file on your desktop. This file can be imported to the Stylus add-on (in the styles manager). Stylish add-on needs to be enabled in order for the .xpi to be able to convert styles.

Note that styles concerning the Firefox user interface will not work anymore in Firefox 57+ (see below for help).

## Why doesn't my favorite style work in Firefox 57+?

Since Firefox 57 only [WebExtensions](https://wiki.mozilla.org/WebExtensions/FAQ) ![external link](https://user-images.githubusercontent.com/136959/44433186-de548e80-a56a-11e8-8947-d3331bd6d7a1.png) (new extension format) are allowed. This has multiple advantages regarding speed and security, but also has the disadvantage that extensions can not style Firefox's user interface (UI), other extensions or any built-in pages anymore. Only webcontent can be styled by Stylus.

Learn how to style the Firefox UI in FF57+ from the [[Styling Firefox UI]] wiki page.

## Why doesn't my favorite style work in Firefox 61+?

Firefox v61+ no longer supports [`@-moz-document` ![external link](https://user-images.githubusercontent.com/136959/44433186-de548e80-a56a-11e8-8947-d3331bd6d7a1.png)](https://developer.mozilla.org/en-US/docs/Web/CSS/@document#Browser_compatibility):

> From version 61: this feature is behind the `layout.css.moz-document.content.enabled` preference (needs to be set to `true`). To change preferences in Firefox, visit `about:config`.

To fix this, copy the `@-moz-document` entries into its corresponding "Applies to" section.

| Before | After |
|:------:|:-----:|
| ![before](https://user-images.githubusercontent.com/136959/43366969-1c554ffc-930b-11e8-8d21-b76c8ea30877.png) |  ![after](https://user-images.githubusercontent.com/136959/43366981-4e097e42-930b-11e8-8590-288ac9de78d4.png) |

The easiest way to do this is to click inside the [[editor|Editor]], then:
* Click the **Export** button under "Mozilla Format".
* Select all content (<kbd>Ctrl</kbd> + <kbd>a</kbd>).
* Cut (<kbd>Ctrl</kbd> + <kbd>x</kbd>).
* Paste (<kbd>Ctrl</kbd> + <kbd>v</kbd>) the content back into the editor.
* A "Paste the Mozilla-format code" dialog box will open. Use the "Overwrite style" button.

## Why doesn't my style that loads external CSS files work?

If your theme loads external CSS files (e.g. via `@import url`); it may not load at all. You might need to click on the Stylus icon, the gear, and then scroll down to "Advanced", then tick the "Patch CSP to allow style assets" setting. It should work after refreshing the page.

## Why did all my styles disappear?

We've heard from a few users that their extension database had been purged. In those cases we found it was due to:

* CCleaner/CCEnhancer clears Firefox HTML5 storage - [no longer a problem](https://singularlabs.com/forums/topic/ccenhancer-firefox-with-stylus-addon/) ![external link](https://user-images.githubusercontent.com/136959/44433186-de548e80-a56a-11e8-8947-d3331bd6d7a1.png) (ref: [#278](https://github.com/openstyles/stylus/issues/278) &amp; [#364](https://github.com/openstyles/stylus/issues/364)).
* CCleaner with Winapp2 in Chrome - [no longer a problem](https://github.com/MoscaDotTo/Winapp2/issues/320) (ref: [#557](https://github.com/openstyles/stylus/issues/557)).
* Chrome Canary bug - [no longer a problem](https://bugs.chromium.org/p/chromium/issues/detail?id=899446) ![external link](https://user-images.githubusercontent.com/136959/44433186-de548e80-a56a-11e8-8947-d3331bd6d7a1.png) (ref: [#528](https://github.com/openstyles/stylus/issues/528)).
* Other file cleaning software?

Before this happens to you, please make sure to [[export your styles regularly|Manager#export-styles]]. It saves a JSON to your local drive.

If this happened to you, then recovering the styles may not be possible. Please [open an issue](https://github.com/openstyles/stylus/issues) and let us know your circumstances (OS & version, browser & version and any associated software).

## Where are my styles stored?

Before resorting to backing up, or restoring all installed styles. It is best to export/import your styles as a JSON file directly from Stylus' manager. The file can me imported & exported from your local drive or Dropbox.

If you need the actual database file (SQLite), then these instructions will help you locate the folder in Chrome & Firefox.

### The first step is to find your extension ID.

* Click on Stylus' icon and open the manager.
* The URL should look something like this:
  * Chrome: `chrome-extension://fpemabieoeblkfplgknpncjfllcnenom/manage.html`
  * Firefox: `moz-extension://6dcf80f8-51c1-4cdc-9624-1304bc1f7c01/manage.html`
* The ID is the part between the `//` and the `/manage.html`.
* You don't need to memorize it, just remember the first four or five characters.

### Locate the profile & database folder:

For Firefox:

* Go to `about:support`.
* Find the "Profile Folder" entry and click on the "Open Folder" button.
* You should end up in a folder like `C:\Users\{username}\AppData\Roaming\Mozilla\Firefox\Profiles\ne06nrtc.default` (Windows). Note the `default` indicates a stable version of Firefox, this will be different for Firefox nightly, developer edition, etc.
* Enter the `storage\default` folder.
* Open the `moz-extension+++{extension ID}` folder. This is where you need to remember the ID from step 1.
* The `idb` folder contains the database files, but it might be best to copy the entire `moz-extension` folder.

For Chrome:

* Go to `chrome://version/`.
* Find the "Profile Path" entry.
* Copy it. It should look something like: `C:\Users\{username}\AppData\Local\Google\Chrome\User Data\Default` (Windows).
* Paste it into File explorer path entry.
* Open the `IndexedDB` folder.
* The folder you're looking for is similar to this `chrome-extension_{extension ID}_0.indexeddb.leveldb`. This is where you need to remember the ID from step 1.
* Copy this entire folder in order to back it up.

## Why is inline search or UserStyles.org broken?

Stylus team has no power over the USo, and is not affiliated with USo in any shape or form. The inline search uses the same API that is used by USo, and their API has been getting more and more unresponsive over time, to the point of being _barely_ usable as of late.

If you'd like to browse through all userstyles available on USo, see the [USo-archive](https://github.com/33kk/uso-archive) project.

## How do I install Stylus from GitHub?

Please refer to the [[Install-Stylus-from-GitHub]] wiki page for detailed instructions.

## How do I maintain my local changes?

When a userstyle is installed from a page, Stylus stores the url of that page internally along with the CSS style.

If that userstyle is then modified or even renamed, it will still maintain the original install location, but all automatic updates of the modified userstyle will be blocked. A manual update of that userstyle is required to update, but be warned that an update *will overwrite* all changes, i.e. **all modifications will be lost**!

To get around this, create a "companion style". Please refer to the [[Writing Styles page|Writing-styles#making-a-companion-style]] for more details.

## What is the easiest way to duplicate a style?

Copy and paste the source code into a new style. We recommend doing this only for styles that won't ever be updated from the original source as the copy will be a "local" style only.

1. Copy the style
    - Open the selected style in the Editor.
    - Click the **"Export"** button under "Mozilla Format". If it is a UserCSS style there is no "Mozilla Format" button. You can copy the code directly from the edit window.
    - If not all content is automatically selected in the popped up window, use (<kbd>Ctrl</kbd> + <kbd>a</kbd>), then Copy (<kbd>Ctrl</kbd> + <kbd>c</kbd>) the style.
2. Paste into a new style
    - Click "Write new style" in the [[manager|Manager]].
    - Paste (<kbd>Ctrl</kbd> + <kbd>v</kbd>) the style into the code block area.
    - If you created a non-UserCSS style, a "Paste the Mozilla-format code" dialog box will open. Use the "Overwrite style" button.
    - Give the style a name, then save.
