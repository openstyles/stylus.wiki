Sorry for my English,  you can edit this page at will...

⚠ If the hotkey is invalid, it is usually because it is occupied in other places. Check methods, such as:

﹂Check the browser's own hotkeys management and extension shortcuts

﹂Check other client software (tray icon or background process)

---
# Global shortcuts
For Chrome, go to  `chrome://extensions/shortcuts#:~:text=Stylus`

<details><summary> screenshot </summary>

![2011_01225914](https://user-images.githubusercontent.com/10995302/97806333-1650d380-1c96-11eb-87fc-13870e00d947.png)
</details>

- **Activate the extension** : i.e. show [Stylus-Popup](https://github.com/openstyles/stylus/wiki/Popup)
- **Manage** : i.e. open Stylus-Manager page
- **Reload Stylus extension** :   i.e. restart Stylus quickly.
- **Turn all styles off** :  customize the hotkey that suits you, and then you can toggle between the original style and your style very quickly.

<details><summary> <kbd> Right-click </kbd> the Stylus icon on the toolbar, you can also see these contextMenu. </summary>

![2011_01230804](https://user-images.githubusercontent.com/10995302/97806560-1d2c1600-1c97-11eb-8d97-bf2126cf66da.png)
</details>

---
# Popup shortcuts
- Style list : 　　<kbd> Right-click </kbd> to open the corresponding style editor.
- `Manage`  button :  <kbd> Right-click </kbd> or Shift-click  opens manager with styles applicable for current site/location.href (not contain the iframe-URLs)
- ••• [See more keyboard-shortcuts in here](https://github.com/openstyles/stylus/wiki/Popup#keyboard-shortcuts)

---
# Manager shortcuts
> Manager:  i.e. `chrome-extension://.../manage.html` page.

- <kbd> Ctrl+F </kbd> or <kbd> / </kbd>  : focus on the search box. 　　<kbd> Esc </kbd> can clear input in search box.

　　If you want to use the browser's own page search, please press `F3/Shift+F3/Ctrl+G/Ctrl+Shift+G` , or press `Alt+D` and then press `Ctrl+F`.

- Style name support first-letter indexing .
- <kbd> Space / Shift+Space </kbd> or PgUp/PgDn : scroll screen  (V1.5.13+)
- `Shift+click` Style name :  open it in new browser window.

---
# Editor shortcuts
<details><summary> ⚠ <strong> Keymap for `Sublime` only. </strong></summary>

![2011_01235601](https://user-images.githubusercontent.com/10995302/97807777-d1309f80-1c9d-11eb-93bc-2460309c2365.png)

Most hotkeys can also be used in other places, e.g. Tampermonkey editor (need to choose Sublime Text).
</details>

<details><summary> ⚠ <strong>Only the parts that are personally important and useful/common are listed here. </strong> 

Click the ⓘ button to view the complete information. It can not only search for names, but also directly press the hotkey to search, which is very convenient. </summary>

![2011_02001125](https://user-images.githubusercontent.com/10995302/97808176-5e74f380-1ca0-11eb-8f11-5bf662fc10a6.png)
</details>

⚠ Also includes shortcuts outside the scope of Keymap `Sublime`


Since V1.5.15, [Line number area accepts mouse clicks now:](https://github.com/openstyles/stylus/pull/1126): 

`Left-click`  ꘌ `Ctrl+F2` toggles bookmark  

`Right-click/ Ctrl+Right-click ` ꘌ `F2/Shift+F2` : goes to the next/previous  bookmark  

`Middle-click` ꘌ `Alt+F2` : selects all bookmarked positions, useful when multi-editing 



 ⌨ | feature | supplement
--- |--- |--- |
Ctrl+V | can Import | when clipboard `^@-moz-document ....` content
Alt+PgUp/PgDn | prev/next section-editor | can also for UserCSS
Alt+Enter | toggle Style |
Ctrl+Shift+Wheel | scroll body-scrollbar, instead of editor-scrollbar |
Ctrl+Pause | toggle Editor Focus |  ⓘ closest editor should have at least 2 lines visible
Ctrl+K⥅Ctrl+C | scroll into in center view | especially useful after `F5` reload: 1) click Toc of multi-section; 2) `Ctrl+K⥅Ctrl+C`  can scroll into active-line
 |  |
Ctrl+S |  no need to explain |
Ctrl+Z / Ctrl+Shift+ZꘌCtrl+Y | undo/redo the last edit change |
Ctrl+U / Ctrl+Shift+UꘌAlt+U| undo/redo the last any change |
 |  |
Tab/Shift+Tab | indentation | smart indent
Ctrl+Space | auto complete |
Ctrl+/ | toggle comment only for line  | different `@preprocessor` may be different
Ctrl+Shift+/ | comment for selection or under cursor |
 |  |
holding `Ctrl` + selection/double-click | multi-editing (`Esc` to exit) |
Ctrl+D | multi-editing (`Esc` to exit) |
Ctrl+K⥅Ctrl+D  | skip the current a selection and to next |
Alt+F3 | highlight find all selection or word under cursor |
 |  |
Ctrl+Alt+⇅ | vertical column editing | can also holding `Alt` + mouse vertical sliding
Ctrl+Shift+⇅ | swap line up/down |
Ctrl+L | select line |
Ctrl+J | join lines |
Ctrl+G | go to line |
 |  |
 |  |
Ctrl+F | show the search box to find | `Esc` close
F3 / Shift+F3ꘌCtrl+Shift+G | find next/prev | ⚠only for word of `Ctrl+F` search box
Ctrl+F3 / Ctrl+Shift+F3 | find under / under previous | selection or word under cursor
 |  |
Ctrl+H/R  Ctrl+Shift+F/R | replace |
 |  |
Ctrl+F2 | toggle Bookmark | [Line number area accepts mouse clicks](https://github.com/openstyles/stylus/pull/1126)
F2 / Shift+F2 | next/prev Bookmark | [Line number area accepts mouse clicks](https://github.com/openstyles/stylus/pull/1126)
Alt+F2	| select all Bookmarks | [Line number area accepts mouse clicks](https://github.com/openstyles/stylus/pull/1126)
Ctrl+Shift+F2 / Ctrl+K⥅Ctrl+G | clear all Bookmarks |
 |  |
Ctrl+Enter / Ctrl+Shift+Enter | insert line after/before |
Ctrl+Shift+D | duplicate line/selection |
 |  |
 |  |
Home/End | go line start/end  |
Ctrl+Home/End | go Doc start/end |
 |  |
 |  |
`Ctrl+M` | go to bracket |
`Ctrl+Shift+M` | select between brackets |
`Ctrl+Shift+Space` | ditto, | press in turn to select outside brackets equivalent to `Ctrl+A`
 |  |
 |  |
shift+⇆⇅ |  | or holding `Shift` with mouse click
Shift+Home/End | select to line start/end |
Shift+PgUp/PgDn | select to screen up/down |
Ctrl+Shift+Home/End | select to Doc start/end |
Ctrl+⇆ | fast go group left/right | RegExp "\w+"
Ctrl+Shift+⇆ | fast select group left/right | RegExp "\w+"
Ctrl+Backspace/Delete | delete group before/after |
Ctrl+K⥅ Ctrl+Backspace / Ctrl+K | delete to line start/end |
Ctrl+X/C | cut/copy | can cut/copy cursor-line without selection
 |  |
 |  |
Shift+Ctrl+[/] | fold/unfold |
Ctrl+K⥅Ctrl+1 | fold all |
Ctrl+K⥅Ctrl+J/0 | unfold all |
 |  |
Ctrl+K⥅Ctrl+Space | set an anchor point | equivalent to holding `Shift` with mouse click
Ctrl+K⥅Ctrl+A | select from the anchor point to the current cursor |
Ctrl+K⥅Ctrl+X | jump between anchor point and current cursor |

### 🌟Tips: 
- ⚠These hotkeys not independent, can be used in conjunction with each other, e.g. After Ctrl+D selecting multiple places, continue Ctrl+L to select their lines at the same time.

- About `Ctrl+V` Import :  go to ➔ https://github.com/openstyles/stylus/wiki/FAQ#what-is-the-easiest-way-to-duplicate-a-style

-  `Ctrl+D` is for the selection or the "\w+" word  under the cursora,  it also equivalent to holding `Ctrl` with selection/double-clicking,
and `Ctrl+D` is a multifunctional hotkey. 

e.g. Used to temporarily highlight multiple identical. 

e.g. Used to edit multiple points at the same time, 

If you want to select/highlight all, press `Alt+F3`

e.g. You can use `Ctrl+D` with ☑"Double-clicking selects tokens" , let both together perfectly!
<details>

![2011_02153342](https://user-images.githubusercontent.com/10995302/97841458-d420a400-1d20-11eb-81de-4fa3a7ba92c4.png)For example: `.form-control`  

double-clicking select `.form-control` (CSS syntax)

`Ctrl+D` select  `form` and `control`  (\w+ normal syntax)
</details>

**About jumping:**
- You can use Bookmark to jump cursor. 1) press `Ctrl+F2` / `Lclick` line-number to set a Bookmark.

2) press `F2` / `Shift+F2` / `Rclick` / Ctrl+`Rclick` any line-number to loop jump .

Any behavior can be `Ctrl+F2` as bookmark , e.g. selection or not e.g. multiple cursor positions in a line.

- You can also use `Ctrl+U` / `Ctrl+Shift+UꘌAlt+U`   to jump cursor position. (⚠ please note that it contains history of edit changes)

- After `F5` reload the editor page, how can go back to the active line of the editor?

1) Click TOC  2) `Ctrl+K⥅Ctrl+C`  3) will can go back to the active line of the editor before the reload!

- Colorpicker hotkeys  go to ➔  https://github.com/openstyles/stylus/wiki/Colorpicker