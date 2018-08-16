This article describes temporary installation for testing. See [releases](https://github.com/openstyles/stylus#releases) on the mainpage for permanent installation.

## Contents:

* [Download and Extract the Extension](#download-and-extract-the-extension).
* [Install in Chrome](#install-in-chrome).
* [Install in Firefox](#install-in-firefox).

To test an unreleased update to our extension, you'll need to take a few extra steps to load it into the browser:

## Download and Extract the Extension

* Select the branch (1-2); make sure the clicked button (1) shows "Branch:" followed by the branch name to test.

  ![](https://user-images.githubusercontent.com/136959/34463115-4840b7ac-ee18-11e7-959f-781204f0d2d7.png)

* Click the "Clone or download" button (1) and then click "Download ZIP" (2).

  ![](https://user-images.githubusercontent.com/136959/34463135-83d6b47e-ee18-11e7-98e9-06ffbb291b39.png)

* Extract the ZIP folder in an easy to find location, like the desktop.
  * Extracting a ZIP file is built-in to newer versions of Windows & Mac OS.
  * For older versions, [search Google for "unzip"](https://www.google.com/search?q=unzip). And install the necessary software.

## Install in Chrome

* Open the following URL: `chrome://extensions/`.
* Check the "Developer mode" checkbox at the top (1).
* Click "Load unpacked extension..." (2).

  ![](https://user-images.githubusercontent.com/136959/34462865-973c22b6-ee12-11e7-9d83-344b88fb7730.png)

* Select the extracted "stylus" folder (3) and click "OK" (4).

  ![](https://user-images.githubusercontent.com/136959/34463016-caeb857c-ee15-11e7-940a-98e14fd946a4.png)

* Don't forget to *disable any other versions of Stylus* that are already installed!

## Install in Firefox

* Open the following URL: `about:debugging#addons`
* Click the "Load Temporary Add-on" button (1).
* Select the extracted "stylus" folder (2).
* Select *any* file within the folder (3). Any file will work.
* Click "Open" (4).

  ![firefox developer tools](https://user-images.githubusercontent.com/136959/34463065-39a2de92-ee17-11e7-97fc-04985c34b87b.png)

* Don't forget to *disable any other versions of Stylus* that are already installed!
