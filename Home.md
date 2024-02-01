Welcome to Min! This document explains the basics of how to use Min, and some of the features available. If you have questions, feel free to <a href="https://github.com/minbrowser/min/issues/new">open an issue</a>. If you're interested in contributing to Min, see these instructions for <a href="https://tracker.iplocation.net/txqc/">building Min</a> or <a href="https://github.com/minbrowser/min#contributing-translations">contributing translations</a>.

## The Tab Bar

In Min, the tabs and the search bar are combined into one row to save space. To open the search bar, click on the current tab.

![](https://user-images.githubusercontent.com/10314059/39079314-59f88b52-44dd-11e8-8be6-60b2f29c38bf.gif)

To close the tab, hover over the tab and click on the ![](https://user-images.githubusercontent.com/10314059/39079344-ee1d2e46-44dd-11e8-9604-36b344a2bbf9.png) icon. If you have a trackpad, you can also close the tab by hovering over it and swiping up.

### Private tabs

To create a private tab, open the application menu, and choose "File > New Private Tab". In private tabs, your history won't be saved, and each private tab creates a new session, separate from your regular tabs and all of your other private tabs.

## Search

The searchbar shows information from a few different sources:

* Your history and bookmarks.
  * This includes not only the title and URL of these pages, but also the text content of the page.
* Other tabs you currently have open.
* Search terms that are generated based on the page you are viewing.
  * These are generated entirely on your computer - we don't collect any of your browing data to do this.
* Websites that are included in your [hosts file](https://en.wikipedia.org/wiki/Hosts_(file)).

If you set DuckDuckGo as your search engine, you'll also see search suggestions and information from the [DuckDuckGo API](https://api.duckduckgo.com/api), such as summaries of Wikipedia articles.

### !bangs

If you use DuckDuckGo, the searchbar will also autocomplete [!bangs](https://duckduckgo.com/bang), which let you quickly search on various websites. Additionally, Min includes another set of shortcuts that let you quickly access things within the browser. You can see these in the list below; they'll always work regardless of what search engine you choose.

Action | Description | Examples
--- | --- | ---
`!settings`| Open the settings page | 
`!back` | Navigate backwards | 
`!forward` | Navigate forwards | 
`!screenshot` | Take a screenshot of the current tab | 
`!clearhistory` | Delete all history (excluding bookmarks) | 
`!task` | Switch to a task | `!task 1`, `!task shopping` | 
`!newtask` | Create a new task | `!newtask shopping` | 
`!closetask` | Closes a task | `!closetask shopping` | 
`!nametask` | Renames the current task |
`!movetotask` | Move the current tab to a task | `!movetotask 1`
`!bookmarks` | View or search bookmarks | `!bookmarks recipes`
`!importbookmarks` | Import bookmarks from HTML file |
`!exportbookmarks` | Export bookmarks to HTML file |
`!addbookmark` | Bookmark the current page (optionally with tags) | `!addbookmark tag1 tag2`
`!history` | View a list of the pages you have visited recently |
`!enableblocking` | Enable content blocking on this site |
`!disableblocking` | Disable content blocking on this site |

#### Custom bangs

Regardless of which search engine you choose, you can also create your own bangs for any site you want. To do that, scroll down to the bottom of the Min preferences, and choose "Add custom bang". Then fill in the following fields:

* "Phrase" is the name that you'll type in to run the bang.
* "Description" is an optional longer name to help you remember what the bang does.
* "Redirect URL" is the URL that will open when you run the bang.
  * You can also include text entered after the bang in the URL by placing `%s` in the URL. For example, if you set the redirect URL to `https://example.com/?q=%s`, and then run `!example exampleText`, the URL will become `https://example.com/?q=exampleText`.

## Bookmarks

To access your bookmarks, go to view > bookmarks on macOS or Linux, or click the menu button and choose "bookmarks" on Windows. Hovering over a bookmark will reveal a pencil icon, which you can click on to edit the bookmark.

![](https://user-images.githubusercontent.com/10314059/71755573-cecca180-2e50-11ea-983a-5ae7a4fff490.png)

Min uses tags to organize bookmarks instead of folders. Once you start adding tags to bookmarks, you'll see a bar at the top of the bookmarks list that lets you click on tags to filter by them. (You can also search for tags that aren't shown by typing # followed by the tag).

![](https://user-images.githubusercontent.com/10314059/71755648-2b2fc100-2e51-11ea-9322-28c0cedda8b6.png)

Once you select a tag, the bar will show other tags that are frequently used in combination with it, allowing you to quickly find a bookmark matching a given set of tags.

![](https://user-images.githubusercontent.com/10314059/71755671-531f2480-2e51-11ea-9075-8f5f00910b65.png)

### Importing bookmarks

To import your bookmarks, you'll first need to export them from your current browser as an HTML file. In Firefox, open the library, and choose bookmarks > show all bookmarks. Then click on the button with two up-and-down arrows, and choose "export bookmarks to HTML".

<img src="https://user-images.githubusercontent.com/10314059/71756036-24a24900-2e53-11ea-8467-5d9d3c6cf155.png" width="800"/>

For Chrome, open the menu, and select bookmarks > bookmark manager. Then click on the menu button in the upper-right corner, and choose "export bookmarks".

<img src="https://user-images.githubusercontent.com/10314059/71756072-53202400-2e53-11ea-9f68-5961e97bf7ac.png" width="800"/>

For Safari, you can export your bookmarks by going to file > "export bookmarks".

<img src="https://user-images.githubusercontent.com/10314059/71756110-85318600-2e53-11ea-8182-14bcc112fa12.png" width="300"/>

Once you have a bookmarks file, open the searchbar in Min, type `!importbookmarks` and press enter, and select the file you just created. Your bookmarks should appear in the bookmarks list within a few seconds.

## Tasks

The tasks feature lets you split your tabs into sets, similar to the Tab Groups feature from Firefox. To open the Tasks Overlay, click on the menu icon in the upper-right corner of the browser. From there, you can drag-and-drop to rearrange tabs or tasks, or create a new task from the bottom of the list.

## Password Management

Min integrates with password managers (currently Bitwarden and 1Password) to support autofilling credentials from within the browser. To connect a password manager, go to Preferences and select the password manager you want. You'll then be prompted to download a CLI tool for that manager, which you'll need to install. Once you've finished setting up the manager, you'll see a lock icon inside username or password fields, which you can click on to fill credentials for that site.

If you're using Bitwarden on Linux ARM, the provided download link won't work; instead, you'll need to install the CLI using NPM:

```
npm i -g @bitwarden/cli
```
and then restart the browser.

## Focus Mode

Focus mode helps keep you from getting distracted by disabling the ability to open new tabs. To turn on Focus Mode, open the application menu, and go to "View > Focus Mode". To leave focus mode, select the menu item a second time.

## Other settings

**Content Blocking** blocks trackers and ads using the rules from [EasyList and EasyPrivacy](https://easylist.to/). There are also options to block script files and images.

**Dark mode** makes the browser use a dark color scheme. If you enable this option, dark mode will be enabled at all times; otherwise, Min will automatically switch to dark mode between 10 PM and 6 AM.

## Keyboard Shortcuts

```mod``` is the ⌘ key on Mac, or the Ctrl key on Linux and Windows.

Many of these shortcuts can be modified from the Min preferences.

Action | Shortcut Keys | Alternative/Notes
---|---|---
**Navigation** |
highlight location bar | `mod` `l` | `mod` `k`
autofill "www." & ".com" | `mod` `enter` 
back | `mod` `←` | swipe right
forward | `mod` `→` | swipe left
**Tabs** |
new tab | `mod` `t` 
new private tab | `mod` `⇧` `p` 
reload  tab | `mod` `r` | quickly press twice in succession: reloads all tabs
view next tab (right) | `ctl` `tab` | `ctrl` `⇧` `PgDn`
view next tab (left) | `ctl` `⇧` `tab` | `ctrl` `⇧` `PgUp`
view n<sup>th</sup> tab to right | `mod` n | e.g. `mod` `2`
view n<sup>th</sup> tab to left | `mod` `⇧` n | e.g. `mod` `⇧` `2`
open in new tab (in focus) | `⇧` click
open in new tab (background) | `mod` click | middle click
close tab | `mod` `w` | swipe up on tab heading
new task | `mod` `n`
new window | `shift` `mod` `n`
close all tabs in window | `alt` `mod` `shift` `n`
close window | `shift` `mod` `w`
restore previously closed tab | `mod` `⇧` `t`
**Tasks** 
new task | `mod` `n` 
clear task  | `mod` `⇧` `n` | clear all tabs in current task                    
open tasks overlay | `mod` `⇧` `e` | swipe down on tab heading
select a tab from the overlay | `tab` |
switch to n<sup>th</sup> task | `mod` `⇧` `alt` n
view next task | `mod` `]`
view previous task | `mod` `[`
**Other** |
bookmark | `mod` `d` 
history | `mod` `shift` `h`
search in page | `mod` `f` 
zoom in/out | `mod` scroll

## Command Line Arguments
Argument | Usage
---|---
`min <url>` | Open a URL or local HTML file
`-s <search>` | Start a web search with the given term
`-v`, `--version` | Display browser version
`--development-mode` | Launch in development mode (enables developer options and saves data in an isolated `min-development` folder)