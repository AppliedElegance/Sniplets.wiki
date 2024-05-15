A variety of placeholders can be used as replacement fields when pasting or sending sniplets to the clipboard. For Clippings compatibility, including `[NUSUBST]` at the beginning of the sniplet's name will disable processing placeholders and will paste them as-is.

# Clippings Compatible

> These placeholders are 100% compatible with Clippings and will behave the same way whether they are imported from a Clippings backup or exported to Clippings later.

## Basic Placeholders

> These placeholders are replaced automatically.

- `$[NAME]`: The name of the sniplet as shown in the list
- `$[FOLDER]`: The name of the folder containing the Sniplet
- `$[HOSTAPP]`: The application name (Edge or Chrome) and version of your browser
- `$[UA]`: The full User Agent string your browser uses to identify itself

## Date & Time Placeholders

> These placeholders will be replaced with the date/time recorded when a context menu item is clicked or the clipboard feature is activated.

- `$[DATE]`: The default date display for the current locale
- `$[DATE(ddd, MMM DD, YYYY hh:mm:ss A ZZ)]`: The current date and time with custom formatting
- `$[TIME]`: The default time display for the current locale
- `$[TIME(h:mm A Z)]`: The current time with custom formatting

## Custom Placeholders

> These placeholders can be edited each time a sniplet is pasted or sent to the clipboard.

- `$[Custom]`: A blank text placeholder
- `$[Default{Text}]`: A text placeholder with a default value ('Text' in this case)
- `$[Select{Option 1|Option 2|Option 3}]`: A placeholder where specific options can be chosen from a list

## Counters

> These placeholders will begin with a default value and automatically be incremented by 1 each time they are replaced. Since Clippings keeps track of these internally and does not save their initial or current values to a backup file, it is currently not possible to preserve them when moving Sniplets and Clippings. The default value can be set in the settings menu under Counters > Initial Value

- `#[COUNTER]`: A counter with the name 'COUNTER' (can be set to anything) which is replaced with and then adds one to its current value

# Enhanced

> These placeholders are not compatible with Clippings, but provide additional input options. Things Sniplets understands that Clippings doesn't are:
>
> - The automatically replaced keyword `PATH` and it's separator option
> - Spaces in custom placeholder names, like `$[My Custom Field]`
> - Input type specifiers in parentheses like `$[Time(time)]` (which will produce a time picker)

## Basic Placeholders

> These placeholders will be treated as custom placeholders in Clippings, unless they have a modifier in parentheses in which case they will be ignored.

- `$[PATH]`: Automaticaly replaced with the full path to the sniplet separated with a slash ('/')
- `$[PATH( > )]`: The full path to the sniplet separated with custom text (' > ' in this case)

## Simplified Date & Time Placeholders

> The full, long, medium and short keywords can be used as shorthands to format dates & times in your browser's locale.

- `$[DATE(full)]`: Usually the full name of the day of the week followed by the day, month (or month, day) and year (ex. Wednesday, 15 May 2024)
- `$[DATE(long)]`: Usually the day, month and year with the full name of the month written out (ex. June 16, 2024)
- `$[DATE(medium)]`: Usually the day, month and year with the month name shortened (ex. 31 Dec 2024)
- `$[DATE(short)]`: Usually a numeric format that includes the day month and year (ex. 2024-11-27)
- `$[TIME(full)]`: Usually hours, minutes and seconds with the time zone name written out in full (ex. 16:21:59 Irish Standard Time)
- `$[TIME(long)]`: Usually hours, minutes and seconds with the current time zone offset (ex. 4:21 PM GMT+08:00)
- `$[TIME(medium)]`: Usually hours, minutes and seconds (ex. 15:24:07)
- `$[TIME(short)]`: Usually just hours and minutes (ex. 5:30 PM)

## Custom Placeholders

> A [valid input type](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/Input#input_types) can be specified in parentheses after the placeholder name and before the default value. If a custom type is specified along with a default value, the value must be valid for that type. These fields will always be ignored by Clippings.

- `$[Due by(time)]`: A custom type of placeholder (in this case a time picker)
- `$[Color(color){#FFF444}]`: A custom type of placeholder with a default value (in this case a color picker with #FFF444 selected)

## Counters

> The default incrementation of 1 on each replacement can be changed with a custom value in brackets after the name of the counter. For example, if the same number is required multiple times in a snippet, all but the last instance can be set with an increment of 0. Negative numbers are also accepted. The current value of initialized counters can be managed in the settings menu under Counters > Manage. These fields will be ignored by Clippings

- `#[COUNTER(0)]`: Preserves the current value for the next instance
- `#[COUNTER(5)]`: Increments the current value by 5 after replacement
- `#[COUNTER(-1)]`: Decrements the current value by 1 after replacement
