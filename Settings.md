The settings menu can be opened by clicking the gear icon on the top left of the sniplets manager window. These settings will be synchronized across any browsers you are logged into with the same account.

# Icon Action

> Open popup by default

Select what to open when clicking the extension's icon in the browser bar. It's recommended to pin the icon - especially if you use it regularly.

- Open popup: Pop open the sniplet manager directly under the icon and close again as soon as clicked away from
- Open side panel: Open the sniplet manager in a side panel for the current tab, hiding it when you switch tabs
- Toggle side panel: Open the sniplet manager in a persistent side panel that's not associated with any tab

> [!TIP]
> When the toggle side panel option is selected and you switch tabs after opening it, general access to all sites you visit will be required for the direct paste (insert) button to work, since Sniplets will otherwise be blocked from getting to know the page. If needed, a permission prompt will be shown. The other two options associate the sniplet manager with your current tab and so do not suffer this restriction.

# View

## Remember last open folder

> off by default

Remember the last folder you opened and reopen directly to it when next opening the sniplets manager. With this setting on, snipping text from a page will create a new sniplet in the last opened folder rather than the root folder.

## Group folders at top

> on by default

Group Folders together in a separate section at the top of the list. Grouped folders can only be rearranged between them. Turning this setting off will allow individual folders to be arranged anywhere within the list.

## Wrap editor lines

> on by default

Wrap long lines of text in the Sniplets manager's editor fields so it's not clipped. Turning this setting off will turn on horizontal scrolling instead for long lines and may be preferable for editing code blocks.

## Auto-resize editors

> on by default

Shrink long sniplets to a maximum of seven lines when not editing them. Turning this setting off will cause all sniplets to show the entirety of their text at all times making it easier to scroll but potentially harder to peruse. It is often best to turn off this setting when [the setting to collapse editors](#collapse-editors) is turned on.

## Collapse editors

> off by default

Hide editors behind a collapsible button. This can be useful together with [the side panel option](#icon-action) so sniplets can quickly be located and inserted by name without being distracted by their contents.

## Show source field

> off by default

Show an additional field underneath each sniplet for inputting the URL of a source page. While this field can be edited manually, it is meant to be used along with [the auto-save feature for page urls](#save-page-url-as-source).

# Snipping

## Save page URL as source

> off by default

Save the URL of the page a sniplet was snipped from in its data. Source URLs can be viewed and edited by turning on the [Show source field](#show-source-field) [View](#view) option. All sources can be removed from the data by running the [Clear saved sources](#clear-saved-sources) command under the [Stored Data](#stored-data) settings.

## Include tags (experimental)

> off by default

Include any HTML tags (such as `<p>` and `<strong>`) in the selected part of the document when snipping. Depending on the selection, some tags may not be fully included, so any text snipped with this setting turned on should be checked manually and edited as appropriate.

# Pasting

## Auto-tag line breaks

> on by default

When pasting into rich text (`contenteditable="true"`) fields, replace line breaks with `<br>` tags except when they end with a block-level tag.

## Auto-link URLS

> on by default

When pasting into rich text (`contenteditable="true"`) fields, turn unanchored URLs into hyperlinks by surrounding them with appropriate anchor (`<a>`) tags. Both full URLs like `https://www.example.com` and short ones that end with common TLDs like `example.com`, `example.org` and `example.net` will be linked. The matching algorithm used has been custom crafted to be as robust as possible. Any issues should be reported on the issues tab of this repository.

## Auto-link emails

> on by default

When pasting into rich text (`contenteditable="true"`) fields, turn unanchored emails into `mailto:` hyperlinks by surrounding them with appropriate anchor (`<a>`) tags.

# Counters

## Initial Value

> 0 by default to match Clippings

Set the initial value of counters when they are pasted or sent to the clipboard for the first time. 0 or 1 can be selected directly. Selecting Custom will open a dialog box where the value can be set to any integer.

## Manage

> Hidden until a counter placeholder has been used and its value updated

Open an editor where the current value of managed counters can be set directly. This allows usage of a counter placeholder to be rolled back or skipped.

## Clear counters

> Hidden until a counter placeholder has been used and its value updated

Remove all counters from memory, effectively resetting them to the default value.

# Stored Data

## Use data compression

> on by default

Compress folder and sniplet data to maximize the number that can be synced to the cloud. Potentially slower, but not by much and compression allows for up to 10x more data.

> [!CAUTION]
> Turning this setting off may disable sync depending on how much you have saved. Backing up your data is advised before changing this setting.

## Clear saved sources

Remove all saved source URLs from sniplets.

## Clear all data & settings

Remove all data from the extension and reset settings to their defaults.

> [!IMPORTANT]
> Any synchronized browsers that are using local storage will not lose their local data. If switching to sync storage, an option will be show to replace any synced data with the local data, or discard the local data in favour of what is already being synced.

# Backups

## Back up data

Back up the current folders, sniplets and counter values to a local file.

## Back up data & settings

Back up all available folders, sniplets, counter values and settings to a local file.

## Back up for Clippings

Back up folders and sniplets in a file that can easily be imported into [the Clippings extension for Firefox](https://addons.mozilla.org/en-US/firefox/addon/clippings/).

## Import data

Add all folders and sniplets found in the backup file to the current list (may result in duplicates).

## Restore data

Replace the current folders and sniplets with those in a backup file.

> [!TIP]
> In addition to Sniplets' own backup files, Clippings backups in its default json format will also be automatically recognized and restored.

# About

Show the about page which includes the current version number and useful links.
