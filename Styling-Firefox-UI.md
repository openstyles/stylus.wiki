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

## Styling Restricted Mozilla pages

The following information is *mostly* shown in the popup when on a restricted domain. This entry is to expand on the instructions.

Firefox prevents browser extensions from accessing the following domains:

    accounts-static.cdn.mozilla.net,accounts.firefox.com,addons.cdn.mozilla.net,addons.mozilla.org,api.accounts.firefox.com,content.cdn.mozilla.net,discovery.addons.mozilla.org,input.mozilla.org,install.mozilla.org,oauth.accounts.firefox.com,profile.accounts.firefox.com,support.mozilla.org,sync.services.mozilla.com,testpilot.firefox.com

To get access:

* Open `about:config` page in the browser.
* Right-click in the list.
* Choose "New", then "Boolean".
* Paste `privacy.resistFingerprinting.block_mozAddonManager` into the input and click "OK".
* Choose `true` as the value.
* Click "OK"
* If you're using Firefox 60+:
  * On the `about:config` page, search for `extensions.webextensions.restrictedDomains`.
  * Double-click on the entry to edit the value.
  * Remove `addons.mozilla.org` domain from the list.
  * You should end up with the following value:
  
    ```
    accounts-static.cdn.mozilla.net,accounts.firefox.com,addons.cdn.mozilla.net,api.accounts.firefox.com,content.cdn.mozilla.net,discovery.addons.mozilla.org,input.mozilla.org,install.mozilla.org,oauth.accounts.firefox.com,profile.accounts.firefox.com,support.mozilla.org,sync.services.mozilla.com,testpilot.firefox.com
    ```

* Now reload the `addons.mozilla.org` page and the style *should* apply.

### Other Alternatives

If the style isn't applying, it may be due to additional restrictions applied to the page by Mozilla. Your last option would be to import the style, in user.css format, into your `userContent.css` file.

When using Firefox you can have two files in your `profile.default\chrome` directory. `userChrome.css` and `userContent.css`.

(That directory is normally located at...)
* Windows: <code>C:\Users\\<var>username</var>\AppData\Roaming\Mozilla\Firefox\Profiles\\<var>RANDOM</var>.default\chrome\\</code>
* Linux: <code>/home/<var>username</var>/.mozilla/Firefox/Profiles/<var>RANDOM</var>.default/chrome/</code>

If your styles are in `C:\MyStyles` you would add the following line to `userContent.css`:
```
@import url("file:///C:/MyStyles/YourMozillaStyleName.user.css");
```

For Linux it might be:
```
@import url("file:///home/username/MyStyles/YourMozillaStyleName.user.css");
```

Restart Firefox and you should have your style applied to addons.mozilla.org. If you need more help please feel free to stop by [Discord](https://discordapp.com/widget?id=379521691774353408) to discuss the issue further.
