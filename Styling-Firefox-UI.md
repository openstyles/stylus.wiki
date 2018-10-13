## Stylus *cannot* style Firefox's user interface (UI)

Mozilla has opted to *not* create an API allowing WebExtensions to control the browser appearance via CSS, which was previously possible. This means targeting any form of `@-moz-document url("chrome://browser/content/browser.xul")` will *not* work with Stylus. The same goes for the built-in pages like `about:addons`.

You can find details and discussions about removal / inclusion of the Theming API in the following links:
- [Bugzilla Bug 1330328](https://bugzilla.mozilla.org/show_bug.cgi?id=1330328) ![external link](https://user-images.githubusercontent.com/136959/44433186-de548e80-a56a-11e8-8947-d3331bd6d7a1.png), [Bugzilla Bug 1306671](https://bugzilla.mozilla.org/show_bug.cgi?id=1306671) ![external link](https://user-images.githubusercontent.com/136959/44433186-de548e80-a56a-11e8-8947-d3331bd6d7a1.png), more links to come...

## Current Workarounds

If you absolutely can't deal with not being able to modify how the Firefox UI looks, you have a couple of different options.

1. `userChrome.css`.
    - This is a file in your Firefox profile that can change the style of the Firefox UI. This is currently the only thing that can change how Firefox looks. More information on how to do so can be found on both [userchrome.org](https://www.userchrome.org/) ![external link](https://user-images.githubusercontent.com/136959/44433186-de548e80-a56a-11e8-8947-d3331bd6d7a1.png), and [mozillaZine](http://kb.mozillazine.org/index.php?title=UserChrome.css&printable=yes) ![external link](https://user-images.githubusercontent.com/136959/44433186-de548e80-a56a-11e8-8947-d3331bd6d7a1.png).

2. [reStyle](https://addons.mozilla.org/en-US/firefox/addon/re-style/) ![external link](https://user-images.githubusercontent.com/136959/44433186-de548e80-a56a-11e8-8947-d3331bd6d7a1.png), [(source)](https://github.com/NiklasGollenstede/re-style) ![external link](https://user-images.githubusercontent.com/136959/44433186-de548e80-a56a-11e8-8947-d3331bd6d7a1.png). 
    - This extension connects to a server (that you have to install) which automatically saves the `userChrome.css`. The only thing you have to do with this extension is save the CSS, then restart Firefox to see the changes.

A *lot* of excellent information regarding userChrome.css, how you can use it, and some ready-to-use scripts are available in the [CustomCSSforFx Project](https://github.com/Aris-t2/CustomCSSforFx/issues/2#show_issue) ![external link](https://user-images.githubusercontent.com/136959/44433186-de548e80-a56a-11e8-8947-d3331bd6d7a1.png).