This article describes the installation of Stylus **for testing purpose**. See [releases](https://github.com/openstyles/stylus#releases) on the main page for permanent installation.
<br>**BACK UP YOUR STYLES before you begin or
you may lose them.**

## Contents:

* [Download and Extract the Extension](#download-and-extract-the-extension).
* [Install in Chrome](#install-in-chrome).
* [Install in Firefox](#install-in-firefox).
  * [Temporary installation](#temporary-firefox-installation).
  * [Semi-permanent installation](#semi-permanent-firefox-installation).

To test an unreleased update to our extension, you'll need to take a few extra steps to load it into the browser:

## Download and Extract the Extension

* Select the branch (1-2); make sure the clicked button (1) shows "Branch:" followed by the branch name to test.

  ![](https://user-images.githubusercontent.com/136959/34463115-4840b7ac-ee18-11e7-959f-781204f0d2d7.png)

* Click the "Clone or download" button (1) and then click "Download ZIP" (2).

  ![](https://user-images.githubusercontent.com/136959/34463135-83d6b47e-ee18-11e7-98e9-06ffbb291b39.png)

* Extract the ZIP folder in an easy to find location, like the desktop.
  * Extracting a ZIP file is built-in to newer versions of Windows & Mac OS.
  * For older versions, [search Google for "unzip"](https://www.google.com/search?q=unzip) ![external link](https://user-images.githubusercontent.com/136959/44433186-de548e80-a56a-11e8-8947-d3331bd6d7a1.png). And install the necessary software.

## Install in Chrome

* Open the following URL: `chrome://extensions/`.
* Check the "Developer mode" checkbox at the top (1).
* Click "Load unpacked extension..." (2).

  ![](https://user-images.githubusercontent.com/136959/34462865-973c22b6-ee12-11e7-9d83-344b88fb7730.png)

* Select the extracted "stylus" folder (3) and click "OK" (4).

  ![](https://user-images.githubusercontent.com/136959/34463016-caeb857c-ee15-11e7-940a-98e14fd946a4.png)

* Don't forget to *disable any other versions of Stylus* that are already installed!

## Install in Firefox

### Temporary Firefox installation

* Open the following URL: `about:debugging#addons`
* Click the "Load Temporary Add-on" button (1).
* Select the extracted "stylus" folder (2).
* Select *any* file within the folder (3). Any file will work.
* Click "Open" (4).

  ![firefox developer tools](https://user-images.githubusercontent.com/136959/34463065-39a2de92-ee17-11e7-97fc-04985c34b87b.png)

* Don't forget to *disable any other versions of Stylus* that are already installed!
* Also see [Mozilla's video](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Temporary_Installation_in_Firefox) ![external link](https://user-images.githubusercontent.com/136959/44433186-de548e80-a56a-11e8-8947-d3331bd6d7a1.png).

### Semi-permanent Firefox installation

To install Stylus in Firefox without needing to follow the above steps every time you load Firefox:

* First, you'll need to have the [Firefox Developer Edition](https://www.mozilla.org/en-US/firefox/developer/) ![external link](https://user-images.githubusercontent.com/136959/44433186-de548e80-a56a-11e8-8947-d3331bd6d7a1.png) installed.
* Open the `manifest.json` file from the extracted "stylus" folder in an editor.
* Delete the last two closing curly brackets "`}`" and add the following (we're adding Stylus' ID from the Mozilla addons site):

  ```js
    },
    "applications": {
      "gecko": {
        "id": "{7a7a4a92-a2a0-41d1-9fd7-1e92480d612d}"
      }
    }
  }
  ```

* Now zip all of the contents of the stylus folder.
* Go to the Firefox `about:addons` page.
* Click the gear icon and choose "Install Add-on From File..."

  ![install addon from file](https://user-images.githubusercontent.com/136959/44241193-f2be1300-a187-11e8-941a-fe9b3baf8d84.png)

* Select the zipped stylus folder & click the "Open" button.
* If you get a message saying that the add-on could not be installed because it's not verified, then check to make sure you're using the Firefox developer edition; otherwise, you might be out of luck.
