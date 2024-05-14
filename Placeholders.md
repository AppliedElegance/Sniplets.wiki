A variety of placeholders can be used as replacement fields when pasting or sending sniplets to the clipboard. For Clippings compatibility, including `[NUSUBST]` at the beginning of the sniplet's name will disable processing placeholders and will paste them as-is.

## Basic Placeholders

- `$[NAME]`: The name of the sniplet as shown in the list
- `$[FOLDER]`: The name of the folder containing the Sniplet
- `$[PATH]`: The full path to the sniplet separated with `/`; the separator can be customised by including parentheses after the word PATH (`$[PATH( > )]` will separate path names with `  >  `); note that custom delimiters are currently not compatible with Clippings
- `$[HOSTAPP]`: The name and version of your browser
- `$[UA]`: The User Agent your browser identifies as