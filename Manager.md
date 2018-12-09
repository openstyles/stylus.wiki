# Content

* [Opening the manager](#opening-the-manager)
* [Sidebar](#sidebar)
  * [Filters](#filters)
  * [Actions](#actions)
  * [Options](#options)
  * [Backup](#backup)
  * [Links](#links)
* [Entries](#entries)
  * [Enabled checkbox](#enabled-checkbox)
  * [Title](#title)
  * [Entry Actions](#entry-actions)
  * [Applies-to](#applies-to)

# Opening the manager

Open Stylus' manager by clicking on the manager from the extension options page, popup or editor:

* Extension options

  ![from-options](https://user-images.githubusercontent.com/136959/44525339-4956b000-a6a6-11e8-9b87-8e4fd68e09bd.png)
* Popup

  ![from-popup](https://user-images.githubusercontent.com/136959/44525338-4956b000-a6a6-11e8-9fec-9db40f6177c3.png)
* Editor

  ![from-editor](https://user-images.githubusercontent.com/136959/44525340-4956b000-a6a6-11e8-84e2-1133dffdd90f.png)


# Sidebar

All screenshots show the default options set:

<details>
<summary>Screenshot</summary>

<!-- leave a blank line above -->
![sidebar](https://user-images.githubusercontent.com/136959/44562088-89a54500-a71d-11e8-80e1-9816406de371.png)
</details>

## Filters

![filters](https://user-images.githubusercontent.com/136959/44524771-6c806000-a6a4-11e8-9cd4-f61f3f29c9f2.png)

Filter the entries using this block. The search will apply to the entries as you type. If no entries are found, a "Currently applied filters match no styles" message will appear.

### Filter selectors

Check the box to the left of the select to apply the filter to the installed style entries. Any combination of these three filters may be applied at one time.

* **Only enabled styles** vs. **Only disabled styles** - Only show enabled or disabled styles.
* **Only locally created styles** vs. **Only external styles** - Only show locally created styles (i.e. styles created by clicking the "Write new style button") or styles installed from a website.
* **Only UserCSS styles** vs. **Only non-UserCSS styles** - Only show plain or UserCSS styles. [[UserCSS]] styles are styles that can be installed from anywhere; they contain a metadata block at the top of the style.

### Filter input

#### Focus

To focus on the input, click inside, press tab to navigate to it, or press the <kbd>/</kbd>) keyboard shortcut.

#### Query

The search will include entry text from the *name*, *code*, *homepage URL* and sites it is *applied to* unless otherwise specified.

* **Plain text**: Search through all entry data mentioned above. Words less than 3 letters long are ignored.
* **Exact text**: Wrap the query in double quotes, e.g. `".header ~ div"`.
* **URL only**: Add a `url:` prefix to matches the url you put in against all applies to fields.
* **Regular expressions**: Include slashes &amp; tags to apply the regular expression to the entry text data. Include slashes and flags, e.g. `/background(-color)?/gmi`.

Information similar to the above information can be accessed in a popup within the manager by clicking on the information icon (![info-icon](https://user-images.githubusercontent.com/136959/44562158-eb65af00-a71d-11e8-8dcc-cce67aa0857f.png)).

Once a filter is applied, a label will be visible next to the "Filter" title showing `{x} shown of {y} total` meaning of the `{y}` total number of installed styles, only `{x}` styles are now visible in the manager.

![filtered](https://user-images.githubusercontent.com/136959/44524776-6d18f680-a6a4-11e8-8157-ae503b50b18a.png)

In this screenshot, `{x}` is `4` (visible styles) and `{y}` is `6` (total installed styles)

#### Removing the filter

* Click on the "x" inside the filter input - only clears the filter input; the filter selectors will not be modified.
* Click on the "x" to the right of the filter label `{x} shown of {y} total` - Clears *all* filters so that all installed entries will be visible again.

## Actions

![actions](https://user-images.githubusercontent.com/136959/44524777-6d18f680-a6a4-11e8-80c8-e24cf7fb1b83.png)

### Sorting

By default, all installed entries are sorted by title.

Click on the sort selector and choose from the numerous sorting options.

![sort](https://user-images.githubusercontent.com/136959/44527827-92f6c900-a6ad-11e8-9cf6-f0fa7cfaa1bb.png)

The blocks are separated into two major groups: **Title Ascending** (sort from A to Z) and **Title Descending** (sort Z to A)

The sorting down arrow icon (![sort-descending](https://user-images.githubusercontent.com/136959/44554226-bcd3de00-a6f5-11e8-97cd-d49d43e1eb6d.png)) indicates that the group will be sorted in a descending (Z to A) manner. All other groups without this icon will sort the group is an ascending (A to Z) manner. Date groups do not use this icon; instead the text explicitly states if the newest or oldest date is first to prevent confusion.

#### Examples

Combination of groups like "Enabled + Title" will first sort all the enabled styles to the top and disabled at the bottom; then it sorts the enabled & disabled styles separately by title from A to Z.

* Enabled, sorted from A to Z.
* Disabled, sorted from A to Z.

The triple combo "Enabled + UserCSS + Title" will result in the following order of entries:

* Enabled UserCSS, sorted from A to Z.
* Enabled non-UserCSS, sorted from A to Z.
* Disabled UserCSS, sorted from A to Z.
* Disabled non-UserCSS, sorted from A to Z.

If you feel like your preferred group sorting method is missing, please let us know by [contacting us](https://github.com/openstyles/stylus#help).

### Updates

![Update button & icon](https://user-images.githubusercontent.com/136959/44555916-0116ac80-a6fd-11e8-9234-f0021176d45b.png)

The "Check all styles for updates" button can be used to manually check all installed styles for updates. This uses the same method as the automatic update (see [Option auto updates](Options#updates) and [Option manual updates](Options#update-styles)).

If any of the styles were locally edited:

* Those styles will be skipped.
* A block under the **Check all styles...** button will show:
  * A message stating "No updates found".
  * And/or, a new button **Apply all updates (#)** will appear  allowing you to *force update* all locally edited styles. The `(#)` will show the number of styles that will be forcibly updated.
  * And, another button labeled **Check again, I didn't edit any styles!** will appear below the **Apply all updates** button allowing you to check for updates again. In case individual styles were updated.

    ![Update block](https://user-images.githubusercontent.com/136959/44555864-cb71c380-a6fc-11e8-8259-6c57341c3955.png)
* Individual styles may be updated by clicking on the red action button within the style entry.

Click on the update history icon (![update-history](https://user-images.githubusercontent.com/136959/44555262-f6a6e380-a6f9-11e8-9b8c-5a8c23fb7b4c.png)) to review the history of both automatic and manual updates. The log will show the date, and if a style was updated or skipped and the reason why it was skipped.

### Write new Style

![write-new-style](https://user-images.githubusercontent.com/136959/44556022-7b473100-a6fd-11e8-87f9-fe08932888cf.png)

Similar to using **Write style for** in the [popup](https://github.com/openstyles/stylus/wiki/Popup#interface) method except this opens a generic template.

Clicking this button opens the editor.

Checking the **as UserCSS** box will open the editor in UserCSS mode; meaning a generic UserCSS metadata block is included in the editor.

Clicking on the external link icon (![external-link](https://user-images.githubusercontent.com/136959/44557521-5d30ff00-a704-11e8-8727-75001af6a0e4.png)) will open the [[UserCSS]] documentation page.

## Options

![options](https://user-images.githubusercontent.com/136959/44524773-6c806000-a6a4-11e8-8386-9165fbc817a1.png)

### New manage UI layout

Use this checkbox to toggle between the old and new UI layout. The old layout. The new UI layout is more compact and columnar.

### Favicons in applies-to column

Only available for the new manager UI.

When this option is enabled, each applies-to domain, url and url-prefix in the applies to column will include a favicon. There are also attempts to find a valid domain & favicon within any given regular expressions.

![favicons](https://user-images.githubusercontent.com/136959/44524775-6c806000-a6a4-11e8-9e89-e935d14ed2e0.png)

Toggle the dropdown to show the **Grayed out** option which will apply a grayscale filter to all favicons. When the applies to column is hovered by the mouse cursor, the colorized favicons will be visible again.

### Number of applies-to items

Only available for the new manager UI.

Set the maximum number of applies to entries that are visible in the applies-to column. If there are more than the set number, an additional entry showing an ellipsis will be visible. Toggle the ellipsis button (click or tab focus & press <kbd>Enter</kbd>) to show all or compact the list of applies-to entries.

This value has a set range from `1` to `99`. The default is `3`.

### Options UI

Clicking this button will open the [[extension options|Options]].

### Shortcuts

Clicking this button will open the extension [keyboard shortcuts manager](Options#shortcuts).

### Theme

Clicking this button will search userstyles.org for extension themes (https://userstyles.org/styles/browse/chrome-extension ![external link](https://user-images.githubusercontent.com/136959/44433186-de548e80-a56a-11e8-8947-d3331bd6d7a1.png))

## Backup

### Export styles

![export](https://user-images.githubusercontent.com/136959/49692024-2fd25a80-fb15-11e8-9a57-8832ab420257.png)

Hover over the **Export** button to expand the dropdown.

\- Choose **Export styles** to save a [JSON](https://en.wikipedia.org/wiki/JSON) ![external link](https://user-images.githubusercontent.com/136959/44433186-de548e80-a56a-11e8-8947-d3331bd6d7a1.png) formatted file containing all of the installed styles. The file will be saved to your browser's set download location.

\- Choose **Dropbox Export** to save a `stylus.zip` file containing the same JSON formatted file of all the installed styles to the home folder of your Dropbox account. We are discussing adding the ability to rename the zip file &amp; change it's destination folder.

Currently, you *cannot choose* which styles you want to export, but you can edit the locally exported JSON file in a text editor to modify, add or remove styles.

### Import styles

![import](https://user-images.githubusercontent.com/136959/49692023-2fd25a80-fb15-11e8-8732-c7c038138188.png)

There are several methods that can be used to import styles:

\- Hover over the **Import** button to expand the dropdown:

* Choose the **Import styles** button to open the file upload dialog that allows you to choose the file from your computer to upload to the extension.
* Choose **Dropbox Import** to download the `stylus.zip` file from the home folder of your Dropbox account. We are discussing adding the ability to choose which stylus zip file to load.

\- Drag the previously exported JSON file into the manager window, then drop it.

  <details>
  <summary>Screenshot</summary>

  <!-- leave a blank line above -->
  ![drop-files](https://user-images.githubusercontent.com/136959/44558953-92414f80-a70c-11e8-929d-d96ea9efa140.png)
  </details>

Once the styles have been imported, a "Finished importing styles" dialog window will appear and show how many styles were added and updated (meta info only, or both meta and code). At this time, you can also **Undo** the addition of styles.

Note that imported styles are added to or updated in the list of installed styles. **No styles are removed**.

## Links

![links](https://user-images.githubusercontent.com/136959/44524772-6c806000-a6a4-11e8-82b0-b7a0fe4cb67d.png)

### Get styles

Opens a tab to userstyles.org

### Get help

Opens a tab to https://add0n.com/stylus.html#features ![external link](https://user-images.githubusercontent.com/136959/44433186-de548e80-a56a-11e8-8947-d3331bd6d7a1.png) (FAQs section).

### Wiki

Opens a tab to the [[Wiki Home page|Home]].

### Translate

Opens a tab to our Transifex account (https://www.transifex.com/github-7/Stylus ![external link](https://user-images.githubusercontent.com/136959/44433186-de548e80-a56a-11e8-8947-d3331bd6d7a1.png)), to make it easier for user to help contribute translations to our Stylus extension.


# Entries

The main section of the manager page shows all the install entries.

All screenshots shown here are of the new manager UI layout set up in a columnar format.

![plain-vs-usercss](https://user-images.githubusercontent.com/136959/44524774-6c806000-a6a4-11e8-88ae-789a60371011.png)

## **Enabled checkbox**

The first column has a checkbox showing the state of the installed style. Checked means enabled and unchecked disables the style. Disabled entries have reduced opacity.

## **Title**

* The name of the installed style is shown.
* Labels highlighting the **disabled** state and if the style is a **UserCSS** are shown in this column.
* Hover the title to see the date the userstyle was installed/created and when it was last updated.
* Clicking on the title (optionally include <kbd>Ctrl</kbd> or <kbd>Shift</kbd>) to open the userstyle in the editor.

## **Entry Actions**

![entry-actions](https://user-images.githubusercontent.com/136959/44560317-be60ce80-a714-11e8-8a17-33a1dcf774cd.png)

### Homepage

Clicking on the homepage icon (![external-link](https://user-images.githubusercontent.com/136959/44557521-5d30ff00-a704-11e8-8727-75001af6a0e4.png)) opens a new tab to the style's install location, or the style's homepage (if defined in the [`@homepageURL`](UserCSS#homepageurl) in the UserCSS metadata).

This icon is not seen when a style was created in the editor page; but may be added if a UserCSS was created with an `@homepageURL` metadata entry.

### Delete

Clicking the delete icon (![entry-delete](https://user-images.githubusercontent.com/136959/44560623-40052c00-a716-11e8-995a-94640e7b93f0.png)) will delete the entry. A dialog will open to confirm the action.

This icon is *always* seen.

### Update

Clicking on the check for update icon (![entry-update](https://user-images.githubusercontent.com/136959/44560624-40052c00-a716-11e8-9dd6-d4e76e4e3a8c.png)) will manually check the selected style for updates.

The icon will change depending on the state of the style

| State | Message | Screenshot |
|:------|:--------|:----------:|
| Up to date | Style is up to date | ![update-up-to-date](https://user-images.githubusercontent.com/136959/44560820-287a7300-a717-11e8-8bc7-187e556670d1.png) |
| Update available | Install update | ![update-install](https://user-images.githubusercontent.com/136959/44560817-27e1dc80-a717-11e8-8542-b5c8f92a7838.png) |
| Edited locally | This style was edited locally. Forcing an update will overwrite any local edits. | ![update-local-edit](https://user-images.githubusercontent.com/136959/44560818-287a7300-a717-11e8-9fe8-c092c8f3d705.png) |
| Complete | Update completed | ![update-completed](https://user-images.githubusercontent.com/136959/44561286-ab043200-a719-11e8-9c54-d70a3bb0422a.png) |

This icon is not seen if a style was created in the editor page.

### UserCSS Options

Clicking on the UserCSS settings icon (![entry-usercss](https://user-images.githubusercontent.com/136959/44560622-3f6c9580-a716-11e8-9bb0-bed76fcbed8f.png)) will open a dialog containing customizable settings enabled by the UserCSS author.

UserCSS options may include a color picker, select dropdown, toggle switch or text input. These settings are dependent on the UserCSS author's settings provided to you. 

![usercss-settings](https://user-images.githubusercontent.com/1310400/34337378-d439e222-e96f-11e7-890a-b7e0c692ca6c.png)

Some UserCSS styles may not have any settings, and therefore this icon would not appear.

## **Applies-to**

This column shows all of the domain, url, url-prefix and regular expression entries where the style will apply.

The visible number of entries is limited to the [Number of applies-to items](#number-of-applies-to-items) setting, plus one if there are more entries. The last entry is a button containing an ellipsis (`...`).

Clicking on the ellipsis button will toggle the view of applies to entries showing all, or the set limit of entries.

<details>
<summary>Screenshot</summary>

<!-- leave a blank line above -->
![applies-to-toggle](https://user-images.githubusercontent.com/136959/44524778-6d18f680-a6a4-11e8-9ad0-47d353c7aed5.gif)
</details>
