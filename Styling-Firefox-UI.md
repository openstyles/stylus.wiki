# Styling Firefox UI 
## (i.e. Changing how the browser looks)

First and most importantly: 

***
**You *cannot* natively style any Firefox elements through Stylus**
***

Mozilla has opted to *not* create an API allowing Web-Extensions to change how the browser looks. This means targeting any form of `@-moz-document url("chrome://browser/content/browser.xul")` will *not* work with Stylus.

You can find details and discussions about removal/inclusion of the Themeing API in the following links:
- [Theming API](https://bugzilla.mozilla.org/show_bug.cgi?id=1330328), [more](https://bugzilla.mozilla.org/show_bug.cgi?id=1306671), more links to come...

# Current Workarounds

If you absolutely can't deal with not being able to modify how Firefox UI looks, then there are a couple of different options.

1. `userChrome.css`.
    - This is a file found in your firefox profile that *can* change the style of the Firefox UI. This is currently the only thing that can change how Firefox looks. To use it, make the file (if it doesn't exist) and then start targeting elements of the Firefox UI. More information on how to do so can be found both [here](https://www.userchrome.org/), and [here](http://kb.mozillazine.org/index.php?title=UserChrome.css&printable=yes).

2. [reStyle](https://addons.mozilla.org/en-US/firefox/addon/restyle/), [(source)](https://gitlab.com/4151/WebExt/ReStyle). 
    - This extensions connects to a server (that you also have to install) that then automatically writes the `userChrome.css`. The only thing you have to do with this extension is save the css, then restart Firefox to see the changes.

A *LOT* of excellent information regarding userChrome.css and how you can use it is available [here](https://github.com/Aris-t2/CustomCSSforFx).