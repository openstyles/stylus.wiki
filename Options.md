# Contents

* [Opening the options](#opening-the-options)
* [Option settings](#option-settings)
  * [Toolbar icon](#toolbar-icon)
  * [Badge on the toolbar icon](#badge-on-the-toolbar-icon)
    * [Number of styles active for the current site](#number-of-styles-active-for-the-current-site)
    * [Background color](#background-color-)
    * [Background color when disabled](#background-color-when-disabled-)
  * [Popup](#popup)
    * [Popup width (in pixels)](#popup-width-in-pixels)
    * [Open editor in a new window](#open-editor-in-a-new-window)
    * [Styles before commands](#styles-before-commands)
    * [Add white border on the sides](#add-white-border-on-the-sides)
  * [Updates](#updates)
  * [Advanced](#advanced)
    * [Expose iframes via `HTML[stylus-iframe]`](#expose-iframes-via-htmlstylus-iframe)
    * [Add 'Delete' in editor context menu](#add-delete-in-editor-context-menu)
  * [Actions](#actions)
    * [Reset options](#reset-options)
    * [Manage styles](#manage-styles)
    * [Update styles](#update-styles)
    * [Shortcuts](#shortcuts)

# Opening the options

Open Stylus' options by clicking on the option link (or button in Firefox) from the extensions page, or in Stylus' popup and manager:

* Chrome: `chrome://extensions`

  From this page, click on Stylus' "Details" button. You will end up on this page:

  `chrome://extensions/?id=clngdbkpkpeebahjckkjfobafhncgmne`

  ![options-chrome-extension](https://user-images.githubusercontent.com/136959/44525734-8ec7ad00-a6a7-11e8-8814-5fa088f38cc7.png)

  Click anywhere in this entry to open the options.

* Firefox: `about:addons`

  ![options-firefox-addons](https://user-images.githubusercontent.com/136959/33467302-2ae338f4-d619-11e7-840d-05a99d5375ce.png)

* Stylus Popup

  ![](https://user-images.githubusercontent.com/1388389/42277407-9110f756-7f97-11e8-9b5b-a97034758a39.png)

* Stylus Manager

  ![](https://user-images.githubusercontent.com/136959/44523571-ec57fb80-a69f-11e8-812c-72316254d37b.png)

# Option settings

All screenshots show the default options in Chrome:

<details>
<summary>Screenshot</summary>

<!-- leave a blank line above -->
![stylus-options](https://user-images.githubusercontent.com/136959/44470029-5ca64480-a5ee-11e8-98d7-31ada9651abc.png)
</details>


## Toolbar icon

![toolbar-icon](https://user-images.githubusercontent.com/136959/44494952-8766bc00-a633-11e8-92f6-e3338eec9376.png)

Choose between the dark (default setting) or light set of icons based on your browser theme.

The three icons shown correspond to **enabled**, **no styles** and **all disabled** states. The "all disabled" icon is shown when the [popup "Turn all styles off" checkbox](Popup#interface) is set.

| &nbsp; |  Enabled  | No styles | All disabled |
|:-:|:-:|:-:|:-:|
| Dark | ![](https://user-images.githubusercontent.com/136959/44471570-cbd16800-a5f1-11e8-863e-083429a4f7c5.png) | ![](https://user-images.githubusercontent.com/136959/44495132-47ec9f80-a634-11e8-8d8b-3b171f7c78f9.png) | ![](https://user-images.githubusercontent.com/136959/44495511-cb5ac080-a635-11e8-9f6c-0aba64d4dccc.png) |
| Light | ![](https://user-images.githubusercontent.com/136959/44471576-cecc5880-a5f1-11e8-805d-6907d2affa66.png) | ![](https://user-images.githubusercontent.com/136959/44495452-95b5d780-a635-11e8-97b0-baf9dedce6f5.png) | ![](https://user-images.githubusercontent.com/136959/44495453-95b5d780-a635-11e8-9b13-d7fc9a4ee5dd.png) |


## Badge on the toolbar icon

![badge](https://user-images.githubusercontent.com/136959/44496241-42458880-a639-11e8-8b93-46c52d595ef1.png)

The badge shows how many styles are currently active on the page. When no styles are applied, the badge is not shown.

| Enabled | All Disabled |
|:-------:|:------------:|
| ![](https://user-images.githubusercontent.com/136959/44471570-cbd16800-a5f1-11e8-863e-083429a4f7c5.png) | ![](https://user-images.githubusercontent.com/136959/44495511-cb5ac080-a635-11e8-9f6c-0aba64d4dccc.png) |

### Number of styles active for the current site

Enable or Disable the badge.

This option is enabled by default.

### Background color &dagger;

The background color seen when the badge is enabled, and the site has one or more enabled styles.

### Background color when disabled &dagger;

The background color seen when "Turn all styles off" is active.

&dagger; Clicking on either of the background color buttons opens an OS specific color picker. If you have a specific color in mind, make sure to have the RGB or HSL values available. This picker, at least in Windows, does not accept a hex color value.


## Popup

![popup](https://user-images.githubusercontent.com/136959/44494950-8766bc00-a633-11e8-8213-99b9c5190ee9.png)

### Popup width (in pixels)

Set the pixel width of the popup window. The value can be set anywhere from `200` to `800` pixels in width.

With a wider popup, longer style names will be more readable; hovering over the title will show a tooltip of the style's full name.

The default width is `246` (px).

### Open editor in a new window

Setting this option will always open the style editor in a new window.

Doing this will allow a user to edit the style in one window and immediately see the results in the other window.

This option is disabled by default.

### Styles before commands

The command block contains the "Turn all styles off" label and checkbox, "Find styles" link, "Write style for" link and command buttons (Manage, Options &amp; Wiki).

![](https://user-images.githubusercontent.com/1388389/42277276-1dd9e680-7f97-11e8-919c-9ad813e00ead.png)

If this option is set, all styles belonging to the current page will be shown above the command block. Otherwise the command block will be at the top of the popup.

This option is enabled by default (i.e., the command block is at the bottom).

### Add white border on the sides

In versions of Stylus *greater than* 1.5.6, this option will only be seen in **Chrome** browsers between v61 (Sept 2017) and v74 (Feb 2019).

In those versions of Chrome, an unstylable white border will appear above and below the popup. If you apply a style to the Stylus extension, this border may not be aesthetically pleasing. This option adds a white border to either side of the popup.

This option is disabled by default.

![](https://user-images.githubusercontent.com/136959/33921335-c44dface-df88-11e7-9152-ad14e76109ef.png)


## Updates

![updates](https://user-images.githubusercontent.com/136959/44494946-86ce2580-a633-11e8-9512-f6b1a699b535.png)

Set the interval value to the number of hours to check the installed styles for updates.

While updating:

* A [[usercss]] style with an `@updateURL` meta value will have that set url checked, *unless* the style was installed locally (from a `file://` url) for testing.
* Or, the style's original install location will be checked.

Set the interval to zero (`0`) to disable updating of *all* styles.

There is no maximum interval limitation set on this option (e.g. set it to `1000000` if you want).

The default setting is `24` hours.


## Advanced

![advanced](https://user-images.githubusercontent.com/136959/44494948-86ce2580-a633-11e8-9193-85a01d64362a.png)

### Expose iframes via `HTML[stylus-iframe]`

When enabled, the top site domain is exposed within each iframe. This allows the writing of iframe-specific CSS like this:

```css
html[stylus-iframe*="twitter.com"] h1 {
  display:none;
}
```

In other words, because the parent page (e.g. `https://twitter.com`) css **cannot target any elements within the iframe**, this method allows targeting the element from within the iframe.

The HTML tag *within* the `iframe` will have an attribute of `stylus-iframe` set to the URL of the site which includes the iframe.

```html
<!-- iframe embedded on twitter.com -->
<html stylus-iframe="https://twitter.com">
  <head></head>
  <body>
    <h1>Header to hide</h1>
  </body>
  <!-- style injected by Stylus -->
  <style id="stylus-99" type="text/css" class="stylus">
  html[stylus-iframe*="twitter.com"] h1 {
    display:none;
  }
  </style>
</html>
```

If the iframe is embedded from another domain, you'll need to include a specific `@-moz-document` to target the iframe's domain as well:

```css
/* Main target of the userstyle - darken an anime site */
@-moz-document domain("my-favorite-anime-site.com") {
  body {
    background: #000 !important;
    color: #ddd !important;
  }
}

/* Only target the chat-app when it's embedded on the anime site */
@-moz-document domain("chat-app.com") {
  html[stylus-iframe*="my-favorite-anime-site.com"] body {
    background: #000 !important;
    color: #ddd !important;
  }
}
```

This option is disabled by default.

### Add 'Delete' in editor context menu

If enabled, right-clicking selected text within the editor will show a "Delete" option within the context menu.

![](https://user-images.githubusercontent.com/136959/44498127-635ea700-a642-11e8-9d05-390d0deabf38.png)

This option is enabled by default.


## Actions

![actions](https://user-images.githubusercontent.com/136959/44494947-86ce2580-a633-11e8-8bda-b14ebb1eaaba.png)

These action buttons are in the footer of the option settings.

### Reset options

Reset all Stylus settings to their default value.

### Manage styles

Open the style manager page in a new tab.

### Update styles

Force an update of all installed styles.

Using this action will check all styles for updates using the same function that autoupdate styles. This will also reset the autoupdate interval timer.

### Shortcuts

Allows setting the browser shortcut keys to:

* Open the popup (Activate the extension).
* Open the style manager.
* Toggle turning all styles off.

#### Chrome

The browser will navigate to `chrome://extensions/shortcuts`.

![](https://user-images.githubusercontent.com/136959/44498506-7a05fd80-a644-11e8-8b57-8f79f809bd77.png)

Key Combinations ([source](https://developer.chrome.com/apps/commands#usage) ![external link](https://user-images.githubusercontent.com/136959/44433186-de548e80-a56a-11e8-8947-d3331bd6d7a1.png)).

Enter a key or combination of keys (e.g. `Ctrl+Shift+Z`) to activate the shortcut.

If a key combination is already used by the browser (for example, <kbd>Ctrl</kbd>+<kbd>P</kbd>), or by an existing add-on, then you can't override it. You will be allowed to define it, but it won't perform the Stylus action when used.

1. (**Required**) <kbd>Ctrl</kbd>, <kbd>Command</kbd> or <kbd>Alt</kbd>.
2. (**Optional**) Include <kbd>Shift</kbd> modifier; other modifiers are not allowed.
3. (**Required**) Include a supported key:
    * <kbd>A</kbd> through <kbd>Z</kbd>, <kbd>0</kbd> through <kbd>9</kbd>
    * <kbd>Comma</kbd>, <kbd>Period</kbd>, <kbd>Home</kbd>, <kbd>End</kbd>, <kbd>PageUp</kbd>, <kbd>PageDown</kbd>, <kbd>Space</kbd>, <kbd>Insert</kbd>, <kbd>Delete</kbd>
    * Arrow keys (<kbd>Up</kbd>, <kbd>Down</kbd>, <kbd>Left</kbd>, <kbd>Right</kbd>)
    * Media Keys<sup>&Dagger;</sup> (<kbd>MediaNextTrack</kbd>, <kbd>MediaPlayPause</kbd>, <kbd>MediaPrevTrack</kbd>, <kbd>MediaStop</kbd>).

   <sup>&Dagger;</sup> Modifiers (<kbd>Ctrl</kbd>, <kbd>Alt</kbd> or <kbd>Shift</kbd>) are not allowed in combination with Media Keys

#### Firefox

A popup overlaying the options will open

![](https://user-images.githubusercontent.com/136959/44498508-7c685780-a644-11e8-8b09-5ea299d68d3e.png)

Key Combinations ([source](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/manifest.json/commands#Key_combinations)  ![external link](https://user-images.githubusercontent.com/136959/44433186-de548e80-a56a-11e8-8947-d3331bd6d7a1.png)):

1. (**Required**; except for function keys) <kbd>Ctrl</kbd> (or <kbd>Command</kbd>), or <kbd>Alt</kbd>
2. (**Optional**) Include <kbd>Shift</kbd> modifier or any one of <kbd>Ctrl</kbd>, <kbd>Alt</kbd>, <kbd>Command</kbd> and <kbd>MacCtrl</kbd>, which has not been used as the main modifier.
3. (**Required**) Include a supported key:
    * <kbd>A</kbd> through <kbd>Z</kbd>, <kbd>0</kbd> through <kbd>9</kbd>
    * <kbd>F1</kbd> through <kbd>F12</kbd>
    * <kbd>Comma</kbd>, <kbd>Period</kbd>, <kbd>Home</kbd>, <kbd>End</kbd>, <kbd>PageUp</kbd>, <kbd>PageDown</kbd>, <kbd>Space</kbd>, <kbd>Insert</kbd>, <kbd>Delete</kbd>
    * Arrow keys (<kbd>Up</kbd>, <kbd>Down</kbd>, <kbd>Left</kbd>, <kbd>Right</kbd>)

Note: Although the sequence in which you are pushing the modifier keys is arbitrary, the order in the options input field is not. According to item 1, `Shift+Alt+S` is invalid whereas `Alt+Shift+S` is a valid input value.
