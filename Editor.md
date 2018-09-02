# Content

* [Opening the editor](#opening-the-editor)
* [Editor Modes](#editor-modes)
* [Sidebar](#sidebar)
  * [Name](#name)
  * [Enabled](#enabled)
  * [Live Preview](#live-preview)
  * [Save](#save)
  * [Beautify](#beautify)
  * [Back to manage](#back-to-manage)
  * [Mozilla format](#mozilla-format)
    * [Import](#import)
    * [Export](#export)
  * [Options](#options)
    * [Word wrap](#word-wrap)
    * [Use smart indentation](#use-smart-indentation)
    * [Use tabs with smart indentation](#use-tabs-with-smart-indentation)
    * [Autoclose brackets and quotes](#autoclose-brackets-and-quotes)
    * [Autocomplete on typing](#autocomplete-on-typing)
    * [Double-clicking selects tokens](#double-clicking-selects-tokens)
    * [Colorpickers for CSS colors](#colorpickers-for-css-colors)
    * [Display 'Applies to' info](#display--Applies-to--info)
    * [Tab size](#tab-size)
    * [Keymap](#keymap)
    * [Theme](#theme)
    * [Highlight](#highlight)
    * [CSS Linter](#css-linter)
  * [Issues](#issues)
    * [Header](#header)
    * [Code header](#code-header)
    * [Code issues](#code-issues)
* [Editor](#)
  * [Plain CSS mode](#plain-css-mode)
    * [Editor instances](#editor-instances)
    * [Applies to blocks](#applies-to-blocks)
    * [Applies to row for plain CSS](#applies-to-row-for-plain-css)
    * [Section actions](#section-actions)
    * [Pasting into the editor](#pasting-into-the-editor)
  * [UserCSS mode](#usercss-mode)
    * [Editor instances](#editor-instances-1)
    * [Applies to blocks](#applies-to-blocks-1)
    * [Applies to row for UserCSS](#applies-to-row-for-usercss)
    * [Pasting into the editor](#pasting-into-the-editor-1)

# Opening the editor

## Manager

* Click on the userstyle name.
* <kbd>Ctrl</kbd>+click on the userstyle name to open the editor in a new tab.
* <kbd>Shift</kbd>+click on the userstyle name to open the editor in a new window.

![manager-title](https://user-images.githubusercontent.com/136959/44952048-a2f37300-ae3a-11e8-97dd-e53abe568795.png)

## Popup

* Click on the pencil icon.
* <kbd>Ctrl</kbd>+Click on the userstyle name.
* Right-click on the userstyle name.

![popup-title](https://user-images.githubusercontent.com/136959/44952049-a38c0980-ae3a-11e8-910d-35c346840688.png)

# Editor Modes

[CodeMirror](https://github.com/codemirror/CodeMirror) is the editor being used. It was set up with two different modes depending on the type of userstyle being edited. And each mode has some differences:

## Plain userstyle

* Classic userstyle mode.
* Includes Mozilla Format section in the sidebar.
* Each `@-moz-document` has a separate section.
* The 'applies to' widget between sections has additional actions.

## UserCSS userstyle

* UserCSS mode.
* No Mozilla Format section.
* No sections. The entire style can be copy/pasted as one block.
* Additional "Display 'Applies to' info" option to toggle the view of the 'applies to' line widget.

There is no current method to switch back and forth between these two modes, but you can use a combination of copy/pasting and Mozilla format importing/exporting.

<details>
<summary>UserCSS to plain CSS</summary>

<!-- leave a blank line above -->
* Copy the style block immediately after the metadata block.
* Close the editor.
* Click "Write new style" with the "as Usercss" *unchecked* (a non UserCSS style).
* Paste the style into the editor - a "Paste the Mozilla-format code" popup will open.
* Click "Overwrite style".
* Type in a name & save.
</details>
<br>
<details>
<summary>Plain CSS to UserCSS</summary>

<!-- leave a blank line above -->
* Click the "Export" Mozilla Format button.
* Copy the style to the clipboard.
* Go back to the manage page.
* Click "Write new style" with the "as Usercss" *checked*.
* Append the plain CSS style.
* Remove the empty example entry.
* Modify the `@name` entry.
* Save.
</details>


# Sidebar

All screenshots show the default options set:

<details>
<summary>Editor modes</summary>

<!-- leave a blank line above -->
| Plain CSS |  UserCSS  |
|:---------:|:---------:|
| ![edit-sidebar-plain-css](https://user-images.githubusercontent.com/136959/44955667-d2c36a80-ae7c-11e8-9d3b-f825ef0fc45e.png) | ![edit-sidebar](https://user-images.githubusercontent.com/136959/44952130-126a6200-ae3d-11e8-83d2-571d70890738.png) |
</details>

## Name

In **plain userstyle mode**, the style name is added & edited within the name input.

![plain-style-name](https://user-images.githubusercontent.com/136959/44952262-329c2000-ae41-11e8-82f2-72f53e01f5a7.png)

In **UserCSS mode**, the style name input is disabled. The style name is set from the UserCSS `@name` metadata entry.

![usercss-style-name](https://user-images.githubusercontent.com/136959/44952220-d1278180-ae3f-11e8-9337-767eb16dc6b5.png)

## Enabled

This checkbox allows toggling the overall state of the style. On or off. Altering the checkbox has no effect until the style is saved.

## Live preview

This option is not available upon creating a new style. Once the style has been saved, this option appears.

When active, the live preview method will apply the style to the effected page while actively editing the CSS in the editor. This mode does not automatically save the modifications, so leaving the editor will prompt you to save the updated style.

An alert icon will become visible next to the live preview label if there are any parsing errors. Click on it to open a popup showing the issue.

<details>
<summary>Live preview parsing error</summary>

<!-- leave a blank line above -->
![live-preview-error](https://user-images.githubusercontent.com/136959/44955411-621a4f00-ae78-11e8-8b99-c207956ad549.png)
</details>

## Save

Action button to save the modified style. It becomes disabled if the style was not modified to any changes were undone.

Once saved, all pages effected by the style will be automatically updated.

## Beautify

Once this button is clicked, the style will be beautified by re-indenting and applying the selected formatting rules.

A popup will appear (defaults shown)

![beautify](https://user-images.githubusercontent.com/136959/44952451-75132c00-ae44-11e8-9b36-73594e6ea872.png)

Every select dropdown has two options, a space or `\n` (symbol for a carriage return). Modifying these dropdowns will automatically apply the changes to the style in the editor.

**Preserve new lines**, when enabled, will prevent removal of any extra carriage returns within the style, e.g. double carriage returns between certain blocks of CSS will be maintained.

**Indent `@media`, `@supports`**, when enabled, will indent the style within these blocks. Without this enabled, the code within the blocks will be indented to the same level as the wrapper.

**Close** the popup and keep the beautify changes, if any.

**Undo** will revert the beautification, but it will not close the popup. To reapply the beautification, alter one of the options in the popup.

## Back to manage

Closes the editor and prompts you if the page was modified and not saved. Then goes back to the manage page.


## Mozilla Format

This section is only visible when the editor is in plain userstyle mode.

![moz-import-export](https://user-images.githubusercontent.com/136959/44952268-59f2ed00-ae41-11e8-8426-55152302dedb.png)

This section is required because in plain userstyle mode, the `@-moz-document` wrappers are not visible within the editor. Adding these document rules is accomplished using the 'applies to' block at the bottom of every section. In order to preserve these rules, importing & exporting of the Mozilla format is necessary.

Clicking on the information icon (![info-icon](https://user-images.githubusercontent.com/136959/44562158-eb65af00-a71d-11e8-8dcc-cce67aa0857f.png)) shows the following message: The Mozilla format of the code can be submitted to userstyles.org and used with the classic Stylish for Firefox.

### Import

* Clicking "Import" will open a "Paste the Mozilla-format code" popup window.
* Paste in the full userstyle, which includes `@-moz-document` sections into the editor.
* Use the "Overwrite style" button to replace any style currently within the editor with the newly pasted in style.
* Use the "Append to style" button to add the newly pasted in style to the end of the style currently in the editor.

### Export

* Clicking "Export" will open a "Style in Mozilla format" popup window.
* All content will be initially selected.
* Copy the content using (<kbd>Ctrl</kbd> or <kbd>Command</kbd>)+<kbd>c</kbd> (depending on the keymap) or right-click and select copy.
* Paste the style elsewhere.

## Options

![options-common](https://user-images.githubusercontent.com/136959/44952661-84957380-ae4a-11e8-97d7-16a48c44ccf2.png)

### Word wrap

When enabled, lines are wrapped at the screen edge. If disabled, no wrapping occurs and a horizontal scrollbar is necessary to view all the code.

### Use smart indentation

When enabled, CodeMirror will use the context-sensitive indentation that the mode provides (or just indent the same as the line before).

### Use tabs with smart indentation

When enabled, smart indentation is added as a tab instead of the number of spaces as set by the "Tab size" option.

### Autoclose brackets and quotes

CodeMirror will auto-close brackets and quotes when typed. By default, it'll auto-close `()[]{}''""`

### Autocomplete on typing

When enabled, show autocomplete hints.

### Double-clicking selects tokens

When enabled, double-clicking will include tokens, e.g. clicking on `#bada55` will select the hash (`#`) and the hex color (`bada55`). If disabled, only the hex color will be selected.

### Colorpickers for CSS colors

When enabled, a clickable color swatch will appear next to every color definition. Clicking or using the defined shortcut key &ndash; click the configuration icon (![config-icon](https://user-images.githubusercontent.com/136959/44952139-1302f880-ae3d-11e8-90ec-b8511e38b807.png)) next to the label to open the popup &ndash; will allow choosing a color.

See the [[Colorpicker]] wiki page for more details on how to use the popup & set the shortcut key.

### Display 'Applies to' info

![applies-to-toggle](https://user-images.githubusercontent.com/136959/44952849-536b7200-ae4f-11e8-9308-64e786ab8606.png)

This option is only visible when the editor is in UserCSS mode.

When enabled, an "Applies to" line widget is visible *above* each `@-moz-document` block within the style. If disabled, the editor will not show any line widgets and appears to contain one uninterrupted style.

### Tab size

![tab-size](https://user-images.githubusercontent.com/136959/44952888-37b49b80-ae50-11e8-9ac0-d561bcbf0e88.png)

Sets the width of a tab character. Defaults to 4 spaces.

### Keymap

![keymaps](https://user-images.githubusercontent.com/136959/44952135-1302f880-ae3d-11e8-9cd6-cf70177addd0.png)

Set the desired hotkey mapping. Click on the info icon (![info-icon](https://user-images.githubusercontent.com/136959/44562158-eb65af00-a71d-11e8-8dcc-cce67aa0857f.png)) to open a searchable keymap list.

<details>
<summary>Keymap popup</summary>

<!-- leave a blank line above -->
![keymap-popup](https://user-images.githubusercontent.com/136959/44952132-126a6200-ae3d-11e8-9cb4-75a5c2dc0e58.png)
</details>

### Theme

![syntax-themes](https://user-images.githubusercontent.com/136959/44952136-1302f880-ae3d-11e8-8280-3d9f2d036cb1.png)

Select the syntax highlighting theme to be applied to the editor.

### Highlight

![highlight](https://user-images.githubusercontent.com/136959/44952137-1302f880-ae3d-11e8-8887-9af9a7d99b6b.png)

Control the automatic highlighting of current word/selection occurrences in the style editor. The occurrences will highlight within the scrollbar.

* **Token under cursor** - Highlight the occurrences of the word/token under cursor even if nothing is selected.
* **Selection only** - Highlight the occurrences of the currently selected text.
* **Disabled** - Disable highlighting.

### CSS Linter

![linter](https://user-images.githubusercontent.com/136959/44952138-1302f880-ae3d-11e8-9f7d-c30d77944156.png)

Switch between or disable all linters.

* [**CSSLint**](https://github.com/CSSLint/csslint) - Reports syntax linting issues. Meaning it performs an analysis of the style. It does basic syntax checking and it applies a set of rules that can look for problematic patterns or signs of inefficiency. This linter *cannot check* Stylus language or LESS CSS syntaxes.
* [**Stylelint**](https://github.com/stylelint/stylelint) - Uses rules to catch errors, apply limits and enforce stylistic conventions. This linter *can check* LESS and other SugarSS CSS-like syntaxes. Our inclusion of Stylus language support may not be fully supported by this linter.
* **Disabled** - Disable all syntax linting. Parsing errors will still be reported if [live preview](#live-preview) is enabled.

Click the configuration icon (![config-icon](https://user-images.githubusercontent.com/136959/44952139-1302f880-ae3d-11e8-90ec-b8511e38b807.png)) next to the dropdown to open the currently selected linter's rule configuration popup.

<details>
<summary>linter config popup</summary>

<!-- leave a blank line above -->
![lint-config](https://user-images.githubusercontent.com/136959/44955600-79a70700-ae7b-11e8-9efa-4e673f30d380.png)
</details>

<br>
The default rule set contains a minimal set of enabled rules. Modify the settings keeping in mind that the editor must contain valid JSON before it can be saved. A link to the full set rules for the selected linter will also be available within the popup.


## Issues

The issues section will only appear if the [CSS Linter](#css-linter) is not disabled.

![lint-issues](https://user-images.githubusercontent.com/136959/44955451-4bc0c300-ae79-11e8-9e5b-bc18283b4f3d.png)

### Header

* The issues header includes the number of reported linting errors.
* Next to the header is an information icon (![info-icon](https://user-images.githubusercontent.com/136959/44562158-eb65af00-a71d-11e8-8dcc-cce67aa0857f.png)). Clicking on it will open an "Issues popup" (shown in the screenshot). The popup contains a link to all the rules supported by the current linter, and links to specific rules with a reported error.

### Code header

* The **Code #** header reports which block of CSS (relevant only to the plain CSS mode).

### Code issues

* A red x or yellow warning sign will appear reporting the set severity (by the config) of the linting issue.
* Next to the icon will be the line number where the issue occurred.
* Followed by the reported issue. The issue message may be truncated, but hovering over the issue will show the full text.
* Clicking on the issue will scroll the editor window and highlight the line where the issue occurs.
* Within the editor, the same issue icon will appear on the line. Hovering over the icon will report the same error message.


# Editor

## Plain CSS mode

### Editor instances

Based on the number of `@-moz-document` entries, there will be the same number of independent editor windows open. Meaning you will not be able to select all of the CSS for the style unless the [Mozilla format export](#mozilla-format) button is used.

### Applies to blocks

An "Applies to" block will appear **after** every editor.

![plain-css-applies-to](https://user-images.githubusercontent.com/136959/44955846-83cb0480-ae7f-11e8-87bd-e5705eec8d60.png)

#### Applies to row for plain CSS

* Clicking on the info icon (![info-icon](https://user-images.githubusercontent.com/136959/44562158-eb65af00-a71d-11e8-8dcc-cce67aa0857f.png)) will display this message in a popup: Use the 'Applies to' controls to limit what URLs the code in this section applies to.
* Select the `@-moz-document` rule to apply: ([ref](https://developer.mozilla.org/en-US/docs/Web/CSS/@document#Syntax))
  * **URL** (`url()`) matches an exact URL.
  * **URLs starting with** (`url-prefix()`) matches if the document URL starts with the value provided.
  * **URLs on the domain** (`domain()`) matches if the document URL is on the domain provided (or a subdomain of it).
  * **URLs matching the regexp** (`regexp()`) matches if the document URL is matched by the regular expression provided. The expression must match the entire URL. Make sure to escape special characters as needed using two backslashes (`.` becomes `\\.`)
* Enter the URL, partial URL or regular expression in the input next to the dropdown.
* Use the `-` button to delete the entry. Deleting the last entry will hide the dropdown & input and show "Everything". Meaning the style will be applied to every page.

  ![applies-to-everything](https://user-images.githubusercontent.com/136959/44955903-d527c380-ae80-11e8-9c82-268d078ff1fa.png)

* Use the `+` button to add a new dropdown & input to include even more URLs or regular expressions.

#### Section actions

* **Add another section** When only one section is open, this button is visible. Clicking on it will add a new editor instance and applies to block.

  ![add-section](https://user-images.githubusercontent.com/136959/44955947-8169aa00-ae81-11e8-9c2e-e59052988131.png)

* **Clone** when clicked will duplicate the style and all entries of the applies to block.

* **Beautify** when clicked will apply the same stylistic formatting as the [global beautify](#beautify) except only to the specific section.

* **Remove section** is visible with more than one section is active in the userstyle. Clicking it will remove the section above the button and the applies to block.

  ![remove-section](https://user-images.githubusercontent.com/136959/44955946-8169aa00-ae81-11e8-979a-298a1f0b8e1a.png)

* **Add** performs the same actions as "Add another section" but is only visible when more than one section is active.

* **Up** and **Down** arrows will move the selected section before or after the surrounding sections, respectively.

* **Restore removed section** button is only visible after removing a section allowing you to undo the last action. Hovering over the button will show a short preview of the CSS contained in the section that was removed.

  ![restore-section](https://user-images.githubusercontent.com/136959/44952129-126a6200-ae3d-11e8-8790-5eb7831cdf83.png)

### Pasting into the editor

Right-clicking (or use <kbd>Ctrl</kbd>+<kbd>v</kbd> depending on the keymap) and pasting CSS that contains a `@-moz-document` wrapper into any editor section will open a "Paste the Mozilla-format code" popup.

<details>
<summary>Paste Mozilla-format popup</summary>

<!-- leave a blank line above -->
![paste-moz-popup](https://user-images.githubusercontent.com/136959/44952140-1302f880-ae3d-11e8-9160-42144c03159b.png)
</details>

<br>

Use **Overwrite style** to replace *all* the current CSS in the editor with the newly pasted in code, or use **Append to style** to add a new section with the pasted in code added to the end of the current style.

## UserCSS mode

### Editor instances

In this mode, there will only be one instance of the editor. In this case, you will be able to select all of the CSS for the style to copy & paste it elsewhere.

### Applies to blocks

An "Applies to" block will appear **before** every `@-moz-document` block.

![usercss-section](https://user-images.githubusercontent.com/136959/44952133-126a6200-ae3d-11e8-812b-0e51e5e5e5ef.png)

#### Applies to row for UserCSS

* Select the `@-moz-document` rule to apply: ([ref](https://developer.mozilla.org/en-US/docs/Web/CSS/@document#Syntax))
  * **URL** (`url()`) matches an exact URL.
  * **URLs starting with** (`url-prefix()`) matches if the document URL starts with the value provided.
  * **URLs on the domain** (`domain()`) matches if the document URL is on the domain provided (or a subdomain of it).
  * **URLs matching the regexp** (`regexp()`) matches if the document URL is matched by the regular expression provided. The expression must match the entire URL. Make sure to escape special characters as needed using two backslashes (`.` becomes `\\.`)
* Enter the URL, partial URL or regular expression in the input next to the dropdown.
* Use the `-` button to delete the entry. Deleting the last entry will show a popup stating that you cannot remove the last 'applies to' entry. To make the style apply to every page, remove the `@-moz-document` wrapper.
* Use the `+` button to add a new dropdown & input to include even more URLs or regular expressions.

### Pasting into the editor

Right-clicking (or use <kbd>Ctrl</kbd>+<kbd>v</kbd> depending on the keymap) and pasting CSS that contains a `@-moz-document` wrapper into the editor while in UserCSS mode will paste the CSS at the current cursor position and add a new applies to block above it the wrapper.
