# View

## Group folders at top

> on by default

Group Folders together in a separate section at the top of the list. Grouped folders can only be rearranged between them. Turning this setting off will allow individual folders to be arranged anywhere within the list.

## Resize editors automatically

> on by default

Shrink long sniplets to a maximum of 6 lines when not editing them. Turning this setting off will cause all sniplets to show the entirety of their text at all times making it easier to scroll but potentially harder to peruse.

## Show sources field

> off by default

Show an additional field underneath each sniplet for inputting the URL of a source page. While this field can be edited manually, it is meant to be used along with [the auto-save feature for page urls](#save-page-url-as-source).

## Remember last open folder

> off by default

Remember the last folder you opened and reopen directly to it when next opening the sniplets manager. With this setting on, snipping text from a page will create a new sniplet in the last opened folder rather than the root folder.

# Snipping

## Save page URL as source

> off by default

Save the URL of the page a sniplet was snipped from in its data. Source URLs can be viewed and edited by turning on the [Show sources field](#Show-sources-field) [View](#View) option. All sources can be removed from the data by running the [Clear saved sources](#Clear-saved-sources) command under the [Data](#Data) settings.

## Include tags (experimental)

> off by default

Include any HTML tags (such as `<p>` and `<strong>`) in the selected part of the document when snipping. Depending on the selection, some tags may not be fully included, so any text snipped with this setting turned on should be checked manually and edited as appropriate.

# Pasting

## Auto-tag line breaks

> on by default

When pasting into rich text (`contenteditable="true"`) fields, replace line breaks with <br> tags except when they end with a block-level tag. Turning this off will disable new line processing.

## Auto-link URLS

> on by default

When pasting into rich text (`contenteditable="true"`) fields, turn unanchored urls into hyperlinks by surrounding them with appropriate anchor tags. Turning this off will disable url processing.

## Auto-link emails

> on by default

When pasting into rich text (`contenteditable="true"`) fields, turn unanchored emails into `mailto:` hyperlinks by surrounding them with appropriate anchor tags. Turning this off will disable email address processing.

# Counters

## Initial Value

Set the initial value of counters when they are pasted or sent to the clipboard for the first time. 0 or 1 can be selected directly. Selecting Custom will open a dialog box where the value can be set to any integer.

## Manage

> Hidden until a counter placeholder has been used and its value updated

Open an editor where the current value of managed counters can be set directly. This allows usage of a counter placeholder to be rolled back or skipped.

## Clear counters

> Hidden until a counter placeholder has been used and its value updated

Remove all counters from memory, effectively resetting them to the default value.

# Stored Data

## Use data compression

Compress folder and sniplet data to maximize the number that can be synced to the cloud. Compression allows for up to 10x more data, so turning this setting off may disable sync depending on how much you have saved. Backing up your data is advised before changing this setting.

## Clear saved sources

Remove all saved source URLs from sniplets.

## Clear all data & settings

Remove all data from the extension and reset settings to their defaults. Note that this action will not remove sniplets stored locally on other browsers that are signed in with the same user profile.

# Backups

## Back up data

Back up the current folders, sniplets and counter values to a local file.

## Back up data & settings

Back up all available folders, sniplets, counter values and settings to a local file.

## Back up for Clippings

Back up folders and sniplets in a file that can easily be imported into [the Clippings extension for Firefox](https://addons.mozilla.org/en-US/firefox/addon/clippings/).

## Restore data

Replace the current folders and sniplets with those in a backup file. In addition to Sniplets' own backup files, Clippings backups will also be automatically recognized and restored.

# About

Show the about page which includes the current version number and useful links.