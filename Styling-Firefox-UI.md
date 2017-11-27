## Stylus *cannot* style Firefox' user interface (UI)

Mozilla has opted to *not* create an API allowing WebExtensions to control the browser appearance via CSS, which was previously possible. This means targeting any form of `@-moz-document url("chrome://browser/content/browser.xul")` will *not* work with Stylus. The same goes for the built-in pages like `about:addons`.

You can find details and discussions about removal / inclusion of the Theming API in the following links:
- [Bugzilla Bug 1330328](https://bugzilla.mozilla.org/show_bug.cgi?id=1330328), [Bugzilla Bug 1306671](https://bugzilla.mozilla.org/show_bug.cgi?id=1306671), more links to come...

## Current Workarounds

If you absolutely can't deal with not being able to modify how the Firefox UI looks, then there are a couple of different options.

1. `userChrome.css`.
    - This is a file in your Firefox profile that can change the style of the Firefox UI. This is currently the only thing that can change how Firefox looks. More information on how to do so can be found both on [userchrome.org](https://www.userchrome.org/) and [mozillaZine](http://kb.mozillazine.org/index.php?title=UserChrome.css&printable=yes).

2. [reStyle](https://addons.mozilla.org/en-US/firefox/addon/restyle/), [(source)](https://gitlab.com/4151/WebExt/ReStyle). 
    - This extensions connects to a server (that you also have to install) which then automatically writes the `userChrome.css`. The only thing you have to do with this extension is save the CSS, then restart Firefox to see the changes.

A *lot* of excellent information regarding userChrome.css, how you can use it and ready-to-use scripts are available in the [CustomCSSforFx Project](https://github.com/Aris-t2/CustomCSSforFx/issues/2#show_issue).