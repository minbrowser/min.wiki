User scripts allow you to create snippets of Javascript that will run whenever a page is loaded, allowing you to modify the behavior of the page.

To create a userscript, first find the folder where your browsing data is stored. Depending on your operating system, it will be located in one of the following locations:

* `~/library/application support/min` on macOS
* `\users\username\appdata\roaming\min` on Windows
* `/home/username/.config/min` on Linux.

Once you've opened that folder, create a new folder named `userscripts`.

Inside that folder, you can add your scripts. In order to create a script that will run on a specific website, use the website as the file name. For example, to create a script that will only run on GitHub, you would create a file named `github.com.js`. You can also create a `global.js` file, which will run on every website.

In order to run a script on multiple websites, add it to your `global.js` file, and use the `window.location` property to decide whether or not to run the script. For example:
```
if (window.location.hostname === "example.com" || window.location.hostname === "example2.com") {
  //place your script here
}
```
Finally, you must check "Enable user scripts" under "Additional Settings" in Min's Preferences.
## Examples

* Add vim-style keybindings: https://github.com/PalmerAL/min-vim-mode
* Automatically refresh a webpage: https://github.com/h0ek/Min-WebBrowser-Autorefresh
* Display any website using a dark theme: https://github.com/PalmerAL/min-dark-mode-userscript
* Show a tooltip when hovering over a link: https://github.com/PalmerAL/min-link-tooltip-userscript

If you have an example of a script that you've found useful, please upload it to [GitHub Gist](https://gist.github.com/), and add it here!