# Overview

Basically, it's a standard userstyle with metadata in a comment at the start of the code:

```css
/* ==UserStyle==
@name        Example
@namespace   github.com/openstyles/stylus
@version     1.0.0
@description Example
@author      Me
==/UserStyle== */

@-moz-document domain("example.com") {
  a {
    color: red;
  }
}
```

Furthermore it supports advanced features like [self-hosting](#linking), [preprocessor](#preprocessor) and [user-customizable variables](#var) which can be live-switched:

Config screenshot of an installed style  
![Config screenshot of advanced UserCSS example](https://user-images.githubusercontent.com/1310400/34337378-d439e222-e96f-11e7-890a-b7e0c692ca6c.png)  
Corresponding source code
```css
/* ==UserStyle==
@name         Stack Overflow Navbar Enhancer
@description  Move navbar position, change font color, and more.
@namespace    eight04.blogspot
@version      0.1.8
@author       eight04 <eight04@gmail.com> (https://github.com/eight04)
@homepageURL  http://example.com/
@supportURL   http://example.com/issues
@license      unlicense
@preprocessor stylus

@var          color    fontColor 'Font color'    #123456
@var          select   navPos    'Navbar position' {
    "Top": "'top'",
    "Bottom": "'bottom'"
}
@var          checkbox fixNav    'Fixed navbar'  1
@var          text     navHeight  'Navbar height' 60px
==/UserStyle== */

@-moz-document domain("stackoverflow.com") {
  body {
    color: fontColor;
    background: #eee;
  }
  if navPos == 'bottom' {
    body > .container {
      padding-top: 0 !important;
    }
    body > footer {
      padding-bottom: 60px !important;
    }
    body > header {
      top: auto !important;
      bottom: 0 !important;
    }
  }
  if not fixNav {
    body {
      position: relative !important;
    }
    body > header {
      position: absolute !important;
    }
  }
  body > header {
    height: navHeight !important;
  }
}
```

---

# Table of Contents

* [Installation](#installation)
  * [Initial installation](#initial-installation)
  * [Reinstallation](#reinstallation)
* [Managing](#managing)
* [Configuring](#configuring)
* [Creating](#creating)
  * [Change default template](#change-default-template)
  * [Metadata](#metadata)
  * [Choose a preprocessor](#choose-a-preprocessor)
  * [Linting](#linting)
  * [Applies to](#applies-to)
  * [Linking](#linking)
    * [Special cases](#special-cases)
  * [Badges](#badges)
* [Editing](#editing)
* [Usercss Metadata](#usercss-metadata)
  * [`@name`](#name)
  * [`@version`](#version)
  * [`@namespace`](#namespace)
  * [`@description`](#description)
  * [`@author`](#author)
  * [`@homepageURL`](#homepageurl)
  * [`@supportURL`](#supporturl)
  * [`@license`](#license)
  * [`@preprocessor`](#preprocessor)
    * [`less`](#less)
    * [`stylus`](#stylus)
    * [`default`](#default)
    * [`uso`](#uso)
  * [`@var`](#var)
    * [`type`](#type)
    * [`name`](#name-1)
    * [`label`](#label)
    * [`default`](#default-1)
* [xStyle compatibility](#xstyle-compatibility)
* [More examples](#more-examples)

## Installation

### Initial installation

* With the Stylus extension enabled in your browser, open any `{name}.user.css` file and it will automatically open a new browser tab with the usercss ready for installation, along with a few options.
* An "Install" button will be available in the top left corner. Click to install the usercss.
* A *checked* checkbox with "Install update from ..." will be shown.
  * This indicates that when the extension checks for updates, it will use the URL provided to determine if an update is available.
* A "Live reload" checkbox is shown if installing a usercss from a local source (`file:///...`).
  * If checked, after installation, the style within the browser editor will update automatically when the local file is altered.
  * A confirmation will be shown if the local file has been altered and the browser editor style is unsaved.
  * While editing a usercss locally, any issues within the usercss will be shown on the installation page; you may have to switch tabs to see these messages if the browser editor style isn't updating as expected.
  * The live reload ability is lost when the installation page is closed.

### Reinstallation

* Opening a usercss a second time will reveal a "Reinstall" button. Click to reinstall the usercss.
* A *disabled* checked checkbox with "Install update from ..." will be shown. This indicates that the installed style is from the same source.
* A warning will be displayed if the usercss is an older version of the one that is currently installed.

## Managing

The following usercss management options are available on the Stylus extension Manage styles page

Each usercss entry will include one or more of the following icons:

![](https://user-images.githubusercontent.com/136959/31188670-4f60de52-a8fb-11e7-955a-6dc2dca5e011.png)

In order from left-to-right, they represent:

* External link pointing to the source page.
  * Derived from the `@homepageURL` setting.
  * Hovering over the icon will show the URL in the tooltip.
  * This icon will not be present if no `@homepageURL` was defined.
* Delete style ("Delete" tooltip).
* Update style ("Check for update" tooltip):
  * This checks the url from where it was installed.
  * If the "Install update from ..." checkbox was left unchecked during installation, this icon will not be present.
* Usercss configuration (see the next section).

## Configuring

To configure a usercss, go to the manage page and click on the "Configure" icon (Gear icon seen in the screenshot above) to open the dialog.

The contents of the configure dialog depend on the usercss `@var` type settings:

* text - A plain input is provided.
* color - A color type input is shown along with a slider to set the opacity.
* checkbox - A checkbox will be provided; it is styled as a sliding switch.
* select - A select with preset options will be provided.

Make the desired changes and click:

* "Save" to save your current selections.
* "Use default" to reset the configuration to the default settings.
* "Cancel" to igore the current selection changes.

## Creating

To create a usercss format style:

* From the manage page, check the "as Usercss" checkbox next to the "Write new style" button.
* Click on the "Write new style" button.
* A basic usercss template will then be available.

### Change default template

* To change the default usercss template, create a usercss style as described above.
* Within the default template, make any changes to the template to suit your needs.
* Clear the `@name` meta entry. Make it blank after the `@name`.
* Click the "Save" button (or use <kbd>Ctrl</kbd> + <kbd>s</kbd>).
* A confirmation dialog will appear asking if you want to replace the current template, click "Yes".
* The next time the "Write new style" usercss template it used, the modified template will be used.

### Metadata

All usercss styles **require** the following metadata entries:

* `@name`
* `@version`
* `@namespace`
* `@license` (not required, but essential if you want to share your work)

See the full list of supported [usercss metadata](#usercss-metadata) below.

### Choose a preprocessor

The [`@preprocessor`](#preprocessor) setting will determine how variables will be defined in the usercss. It is important to pick the preprocessor and follow the convention:

* `@preprocessor default`, or an omitted `@preprocessor` entry *and* `@var` or `@advance` metadata definitions included - use [CSS variables](https://developer.mozilla.org/docs/Web/CSS/Using_CSS_variables).
* `@preprocessor less` - use [variables in LESS](http://lesscss.org/features/#variables-feature).
* `@preprocessor stylus` - use [variables in stylus-lang](http://stylus-lang.com/docs/variables.html).
* `@preprocessor uso` - use variables following the [userstyles.org placeholder convention](https://userstyles.org/help/coding#help-style-settings-placeholders).

Note: Pure SASS syntax is not currently supported.

### Linting

If enabled, the CSS linter will automatically switch to use stylelint. This is because stylelint supports a ["sugarss" syntax](https://github.com/postcss/sugarss), which closely approximates the Stylus language. However, stylelint does not correctly report all issues in the Stylus language format because of minor differences between the syntax.

### Applies to

* Add additional entries by:
  * Typing any [supported `@-moz-document` matching function](https://developer.mozilla.org/docs/Web/CSS/@document#Syntax) within the editor.
  * Or, clicking an "Add" button within the "Applies to" section.
* Remove entries by:
  * Deleting the `@-moz-document` matching function within the editor.
  * Or, clicking on the "Remove" button within the "Applies to" section. The last entry will not be removed.

*Note*: The documentation for `@document` reports that it is [currently only supported in Firefox](https://developer.mozilla.org/docs/Web/CSS/@document#Browser_compatibility) and must include a `-moz` prefix. This is why we always refer to it as `@-moz-document` within this document.

### Linking

When linking to the .user.css file, you'll need to link to the "raw" version of the style.

* [GitHub Repo](https://github.com/): `https://raw.githubusercontent.com/{USER}/{REPO}/master/{NAME}.user.css`
* [RawGit](http://rawgit.com/): `https://rawgit.com/{USER}/{REPO}/master/{NAME}.user.css`
* [Raw.GitHack](https://raw.githack.com/): `https://raw.githack.com/{USER}/{REPO}/master/{NAME}.user.css`
* [GitCDN](https://gitcdn.xyz/): `https://gitcdn.xyz/repo/{USER}/{REPO}/master/{NAME}.user.css`
* [Bitbucket](https://bitbucket.org/): `https://bitbucket.org/{USER}/{REPO}/raw/HEAD/{NAME}.user.css`
* [GitLab](https://gitlab.com/): `https://gitlab.com/{USER}/{REPO}/raw/master/{NAME}.user.css`

#### Special cases:

* [GitHub Gist](https://gist.github.com/): `https://gist.github.com/{USER}/{SHA}/raw/{REVISION-SHA}/{NAME}.user.css`

Remove the `{REVISION-SHA}` to get the latest version.

* [GitLab Snippets](https://gitlab.com/dashboard/snippets): `https://gitlab.com/{USER}/{REPO}/snippets/{ID}/raw?type=.user.css`

The `?type=.user.css` dummy search parameter *must* be manually added to the link to ensure that the usercss file is detected by Stylus.

### Badges

Add a badge to let users know your style can be installed directly

* ![](https://img.shields.io/badge/Install%20directly%20with-Stylus-00adad.svg) 

  `[![Install directly with Stylus](https://img.shields.io/badge/Install%20directly%20with-Stylus-00adad.svg)](MY.USER.CSS)`

* ![](https://img.shields.io/badge/Install%20directly%20with-Stylus-285959.svg)

  `[![Install directly with Stylus](https://img.shields.io/badge/Install%20directly%20with-Stylus-285959.svg)](MY.USER.CSS)`

* ![](https://img.shields.io/badge/Install%20directly%20with-Stylus-238b8b.svg)

  `[![Install directly with Stylus](https://img.shields.io/badge/Install%20directly%20with-Stylus-238b8b.svg)](MY.USER.CSS)`

Replace `MY.USER.CSS` with a direct link to your style in `user.css` format (e.g. GitHub's raw url - `https://raw.githubusercontent.com/{user}/{repo}/master/my-style.user.css`).

Don't forget that the file must end in `.user.css` otherwise Stylus won't recognize it as such.

## Editing

**TO DO**

For general help on editing, see [[Writing styles]]

## Usercss Metadata

### `@name`

The name of the usercss. **Mandatory**.

The combination of `@name` and `@namespace` must be unique for each usercss.

Example:

    @name my user style

### `@version`

The usercss version. **Mandatory**.

This is used for the update check.

Follow [semver](http://semver.org/) versioning.

Example:

    @version 1.0.0

### `@namespace`

The namespace of the usercss. **Mandatory**.

The combination of `@name` and `@namespace` must be unique for each usercss.

Example:

    @namespace https://github.com/octocat

### `@description`

A short significant description.

Example:

    @description A usercss style to make people happy

### `@author`

The usercss author.

If a URL is included (wrapped in parentheses), it will be shown as an external link on the install page.

If an email is included (wrapped in angle brackets), it will be shown as a "mailto" link on the install page.

Example:

    @author me <my-email@my-site.com> (http://my-site.com)
    
`<email>` and `(url)` are optional.

### `@homepageURL`

The authors homepage that is used in Stylus' manage and edit pages to link to usercss source.

Example:

    @homepageURL https://github.com/octocat/Spoon-Knife

### `@supportURL`

The URL the user can report issues to the usercss author.

Example:

    @supportURL https://github.com/octocat/Spoon-Knife/issues

### `@license`

Include a license based on the [SPDX license identifier](https://spdx.org/licenses/). **Essential**.

Example:

    @license CC-BY-SA-4.0

If [no license](https://choosealicense.com/no-license/) is included, it will be assumed that no one can use, copy, distribute, or modify the work.

### `@preprocessor`

Applies a CSS preprocessor.
The preprocessors listed below are supported.

#### `less`

See [documentation for LESS](http://lesscss.org/features/).

#### `stylus`

This setting will use the [Stylus language](http://stylus-lang.com/) preprocessor on the UserCSS.

* Please refer to their documentation for more details about Stylus' selectors, variables, interpolation, operators, etc.
* Also be aware that not all functionality may be available, such as `@import`, `@require` and `@font-face`.

The UserCSS variable definition

    @var text myFontSize "Select a font size" 14px

will be compiled to a Stylus-lang definition

    myFontSize = 14px

which is then concatenated to the source code and compiled with Stylus-lang.

#### `default`

This is set if

* `@preprocessor default` is set, or
* Missing `@preprocessor` meta and no variable is defined by `@var` or `@advanced`.

With the default preprocessor set, a UserCSS variable definition will generate a variable list:

    @preprocessor default
    @var text myFontSize "Select a font size" 16px

This is compiled and concatenated to each section of style. The above variable becomes:

```css
:root {
  --myFontSize: 16px;
}
```

In this case, the variable is used in the style as a css variable:

```css
.component {
  font-size: var(--myFontSize);
}
```

#### `uso`

This (userstyle.org) mode is used if:

* `@preprocessor` is set to `uso` or
* `@preprocessor` is missing, and there are variables defined by `@var` or `@advanced`.

This mode replaces [userstyle.org placeholders](https://userstyles.org/help/coding#help-style-settings-placeholders) (`/*[[variable-name]]*/`) with its value recursively.

### `@var`

Define a variable to be used by the Stylus language preprocessor or userstyle.org placeholder.

This is interchangeable with `@advanced` (used by xStyle).

Example:

    /* @var type name label default */
    @var select nav-color 'Navbar color' {
      "Red": "red",
      "Gray": "grey"
    }

Within in the style, refer to the above variable as follows:

* `nav-color` (When `@preprocessor stylus` is set)
* `/*[[nav-color]]*/` (When `@preprocessor` is set to `uso` or is undefined).


The `@var` includes the following properties in this order:

    @var <type> <name> <label> <default>

All properties are required, but for the `select` type some can be combined if they're the same.

#### `type`

Choose one of these types to be used within the configuration menu

* text - Provides a plain input.
* color - Provides color type input with alpha slider.
* checkbox - Provides a checkbox
* select - Provides a select element (Same as `dropdown` and `image` types provided by xStyle)

#### `name`

The name of the variable (must match regular expression `/[\w-]+/`).

This name is used within the style as either a stylus language variable (`my-variable`), or userstyle.org placeholder (`/*[[my-variable]]*/`).

#### `label`

The label shown in the configuration popup. Must be enclosed with quote (`'` or `"`) if the string contains spaces.

#### `default`

The default value for the variable. Having a default value isn't optional.

* `text` - Include a string value.
* `color` - Use a hex (3, 4, 6 or 8-digit hex codes), rgb or rgba color.
* `checkbox` - Set as `1` for checked or `0` for unchecked.
* `select`
  * Use a JSON format for the values set in the select's options.
  * Each key:value pair represents an option.
  * The key is composed with `OPTION_NAME:OPTION_LABEL`. Option name must be unique from each other:
    ```
    @var select font-bkgd 'Font bkgd' {
      "near_black:Near Black": "#111111",
      "near_white:Near White": "#eeeeee"
    }
    ```
  * If the option name, label, and value are the same, it can be shortened to an array. For example:
    ```stylus
    /* ...
    @preprocessor stylus
    @var select font-name 'Font name' ["Arial", "Consolas", "Times New Roman"]
    ... */
    @-moz-document domain("example.com") {
      body {
        font-family: font-name;
      }
    }
    ```
  * If the value equals the name, it can be shortened to an array. For example:
    ```stylus
    /* ...
    @preprocessor stylus
    @var select theme 'Theme' ["dark:Dark theme", "light:Light theme"]
    ... */
    @-moz-document domain("example.com") {
      body {
        if theme == 'dark' {
          ...
        } else if theme == 'light' {
          ...
        }
      }
    }
    ```
  * Option name can be omitted:
    ```
    @var select font-bkgd 'Font bkgd' {
      "Near Black": "#111111",
      "Near White": "#eeeeee"
    }
    ```
    In this case, the key (option label) is used as the option name, and the setting will be lost if the the key is modified during updates.
  * Use backtick (`` ` ``) to enclose multi-line string.

#### Examples

```css
/* ==UserStyle==
@name         test
@description  usercss example
@namespace    example.com
@author       me
@version      0.1.0
@preprocessor stylus
@var text     font-size   'Font size'    1.1em
@var color    font-color  'Font color'   #123456
@var checkbox font-enable 'Font enabled' 1
@var select   font-name   'Font name'    ["Arial", "Consolas", "Times New Roman"]
@var select   font-bkgd   'Font bkgd'    {
  "Near Black": "#111111",
  "Near White": "#eeeeee"
}
@var text     bkgd-img    'Bkgd image'   ''http://example.com/bkgd.jpg''
==/UserStyle== */
@-moz-document domain("example.com") {
  if font-enable {
    body {
      font-size: font-size;
      font-family: font-name;
      color: font-color;
      background-color: font-bkgd;
      /* This format will not allow setting this value to "none" */
      background-image: url(bkgd-img);
    }
  }
}
```

## xStyle compatibility

The [xStyle extension](https://github.com/FirefoxBar/xStyle) also provides usercss metadata which differs slightly from our specificiation.

If writing a new style, make sure to set the `@preprocessor` appropriately. At the time of this writing, the Stylus language preprocessor is not supported by xStyle.

Our implementation supports use of:

* `@preprocessor` must be either undefined, or set to `uso` in the metadata.
  * The usercss placeholder (`/*[[my-variable]]*/`) must be used to reference `@advanced` variable names.
* `@advanced` interchangeable with our `@var` definition.
* [`dropdown`](https://github.com/FirefoxBar/xStyle/wiki/Style-format#dropdown) type - Supported but use of `<<<EOT` and `EOT;` is *required*.
* [`image`](https://github.com/FirefoxBar/xStyle/wiki/Style-format#image) types - supported

For more details, see the [xStyle options](https://github.com/FirefoxBar/xStyle/wiki/Style-format#use-advanced-options-in-styles) documentation.

Example:

```css
/* ==UserStyle==
@name      test
@namespace tester
@version   0.1.0
@license   unlicense

@advanced  text     a_text       "A Text"  "SomeWords"
@advanced  color    a_color      "A Color" #ffffff;
@advanced  dropdown a_background "Your browser" {
  fx "Firefox" <<<EOT
background-color: red; EOT;
  cr "Chrome" <<<EOT
background-color: green; EOT;
}
@advanced  image    a_background_image "Page background" {
  bg_1 "Background 1" "http://example.com/example.jpg"
  bg_2 "Background 2" "http://example.com/photo.php?id=_A_IMAGE_ID_"
}
==/UserStyle== */

@-moz-document domain("my-site.com") {
  div.message:after {
    content: /*[[a_text]]*/;
  }
  div.message {
    color: /*[[a_color]]*/
    /*[[a_background]]*/
    background-image: url(/*[[a_background_image]]*/);
  }
}
```

## More examples

The settings on userstyles.org allows users to choose a default image or set a custom image. In this usercss example, a combination of select and text are used to give these choices to the user:

* Using `@var`

```css
/* ==UserStyle==
@name        Background image
@description How to add a default & custom background image
@namespace   examples
@version     0.1.0
@var select bg-selected "Background image" {
 "Default image 1": "url(https://mysite.com/default-background-1.jpg)",
 "Default image 2": "url(https://mysite.com/default-background-2.jpg)",
 "Custom": "var(--bg-custom, none)",
 "None": "none"
}
@var text bg-custom "Custom Background; include url()" "url()"
==/UserStyle== */

@-moz-document domain("mysite.com") {
  body {
    background-color: #222 !important;
    background-image: var(--bg-selected) !important;
  }
}
```

* Using `@advanced`:

```css
/* ==UserStyle==
@name        Background image
@description How to add a default & custom background image
@namespace   examples
@version     0.1.0
@advanced dropdown bg-selected "Background image" {
 image1 "Default image 1" <<<EOT
 url(https://mysite.com/default-background-1.jpg) EOT;
 image2 "Default image 2" <<<EOT
 url(https://mysite.com/default-background-2.jpg) EOT;
 custom "Custom background" <<<EOT
 var(--bg-custom, none) EOT;
 noBG "None" <<<EOT
 none EOT;
}
@advanced text bg-custom "Custom Background; include url()" "url()"
==/UserStyle== */

@-moz-document domain("mysite.com") {
  :root {
    --bg-custom: /*[[bg-custom]]*/
  }
  body {
    background-color: #222 !important;
    background-image: /*[[bg-selected]]*/ !important;
  }
}
```