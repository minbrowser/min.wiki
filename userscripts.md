User scripts allow you to modify webpages and add features to Min by creating snippets of JavaScript that will run after a page loads or that can be run on command.

To create a userscript, go to Min's Preferences, check "Enable User Scripts", then click "Show script directory". Depending on your operating system, this will open one of the following folders:

* `~/Library/Application Support/Min/userscripts` on macOS
* `%AppData%\Min\Userscripts` on Windows (which opens `C:\Users\username\AppData\Roaming`)
* `/home/username/.config/Min/userscripts` on Linux.

Next, create a new file inside this folder for your script, called whatever you'd like. At the top of your file, you'll need to add a header specifying when and where your script should run. The basic header template looks like this:

```
// ==UserScript==
// @name Example Script
// @match *
// @exclude example.com
// @run-at document-start
// ==/UserScript==
```

You can include as many `match` or `exclude` rules as you want, and your script will run on every page that matches and isn't excluded. These rules also support wildcards, such as `*.google.com`.

If you want to choose when to run your script instead, you can specify `@run-at context-menu`, and an item will be added to the context menu to run your script. Scripts can also be run from the searchbar by typing `!run` and then searching for the name of your script.

Scripts must be saved as a `.js` file (for example, `my-script.js`). If you are on Windows, make sure to turn on [file name extensions](https://www.tenforums.com/tutorials/62842-hide-show-file-name-extensions-windows-10-a.html#option1) to see the full file name.

Once you've saved your script, the updated script will run the next time you reload a tab or navigate to a new page.

## Examples

* Add vim-style keybindings: https://github.com/PalmerAL/min-vim-mode
* Automatically refresh a webpage: https://github.com/h0ek/Min-WebBrowser-Autorefresh
* Display any website using a dark theme: https://github.com/PalmerAL/min-dark-mode-userscript
* Display all websites with hue-preserving dark theme: https://gist.github.com/clort81/2d6ffd10ceff428ce080b5f3e89b423e
* Show a tooltip when hovering over a link: https://github.com/PalmerAL/min-link-tooltip-userscript
* Block YouTube elements (like the Comments, Feed, etc.): https://github.com/Syndamia/min-youtube-element-blocker
* Get emojis with a right click: https://gist.github.com/manoger/fca7c36b0a87875a8377d37c3f4fe830
* Pretty Print raw JSON response: https://gist.github.com/CoderPrans/4fef0ec7fec3935533d4ce567d9a5819
* Custom CSS and [Overlay Scrollbars](https://kingsora.github.io/OverlayScrollbars/#!overview)  scrollbars: https://github.com/ivancizik/min-css-scrollbar-userscript
* Redirect websites to their privacy-supporting mirrors (YouTube/invidio, Twitter/nitter, etc): [min-browser-freestance](https://github.com/danrobi11/min-browser-freestance)
* Generate timestamped full page screenshot of a webpage: [min-browser-full-screenshot](https://github.com/bgwsr/min-browser-scripts/blob/master/full-screenshot.js)
* Turn all web pages greyscale: https://gist.github.com/flber/a742a82ef0daba77c04b058bab1bb52f
* Easily post to the [Pinboard](https://pinboard.in) bookmarking service: https://github.com/incanus/min-post-to-pinboard
* Mail current tab URL & title in your desktop mail client: https://github.com/incanus/min-mail-current-page
* A collection of userscripts: https://github.com/Sestowner/min-userscripts
* Translate selected text with DeepL: https://github.com/xpmn/min-userscripts/blob/main/To-DeepL.js
* Translate selected text with LibreTranslate: https://github.com/clayzenx/min-browser-selected-text-translator
* Create new bookmark in [linkding](https://github.com/sissbruecker/linkding) bookmark service from context menu: https://github.com/weases/min-userscripts/blob/main/CreateBookmarkInLinkding.js
* Integrate [Keepa price tracker](https://www.keepa.com) on amazon product pages: https://github.com/weases/min-userscripts/blob/main/IntegrateKeepaPriceChart.js
* Another collection of userscripts, feel free to contribute too: https://github.com/mblithium/my-min-userscripts-collection
* Use native video controls for YouTube Shorts and Instagram Reels: https://github.com/PalmerAL/min-video-controls-userscript
* Visual Speaker by Yuriy Ku for gutenberg.org books: https://github.com/riyku/userscripts
* Bass boosted (ctrl+b slide bass): https://gist.github.com/alisanoelia/8e14f5e4cb79241d0bf99aeba1708a1e
* Low Cpu: https://github.com/COWANBAS/Limitar-Cpu
* Clean Browser Cache: https://github.com/COWANBAS/Clean_Cache
* Full screen min ever: https://github.com/COWANBAS/Tela_Cheia
* My settings in min browser for more privacy, performance and block youtube ads for one clean navigation: https://github.com/COWANBAS/My_Min_Settings [I hope you like it :)]
* Apply your CSS styles to the current page (and domain): https://gist.github.com/alsanan/78e804bef2fbcdc67f05bfcb86105333
* Delete current selection (context menu): https://gist.github.com/alsanan/a26384c20f2d3f822e1fe32624419e42
* Press ctrl+Del to delete current selection on every page: https://gist.github.com/alsanan/6b25b9e547d3ce7b08755986d306767b
* Select element with cursor then click to delete (context menu): https://gist.github.com/alsanan/fad97b92912108ba00f6837a6a0376b8
* Show current page through instapaper to improve readability (context-menu): https://gist.github.com/alsanan/1212d5478b7b9f09cae6bb92536ef66e
* HTTP unsafe URL warning with optional HTTPS redirect: https://gist.github.com/alsanan/2bb70ef62a9958cb182ce670eea7d7f2

This article is editable as long as you have a GitHub account - if you have an example of a script that you've made, please upload it to [GitHub Gist](https://gist.github.com/), and add it here!