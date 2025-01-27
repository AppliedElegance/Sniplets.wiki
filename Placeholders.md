A variety of placeholders can be used as replacement fields when pasting or sending sniplets to the clipboard. For Clippings compatibility, including `[NUSUBST]` at the beginning of the sniplet's name will disable processing placeholders and will paste them as-is.

# Clippings-Compatible Placeholders

These placeholders are 100% compatible with Clippings and will behave the same way whether they are imported from a Clippings backup or exported to Clippings later.

## Basic Placeholders

These placeholders are replaced automatically.

- `$[NAME]`: The name of the sniplet as shown in the list
- `$[FOLDER]`: The name of the folder containing the Sniplet
- `$[HOSTAPP]`: The application name (Edge or Chrome) and version of your browser
- `$[UA]`: The full User Agent string your browser uses to identify itself

## Date & Time Placeholders

These placeholders will be replaced with the date/time recorded when pasting or sending to clipboard

- `$[DATE]`: The default date display for the current locale

Available custom formats:

```xquery
$[DATE(dddd, MMMM Do, YYYY)]
$[DATE(MMMM D, YYYY)]
$[DATE(MM/DD/YYYY)]
$[DATE(YYYY-MM-DD)]
$[DATE(D MMMM YYYY)]
$[DATE(D.M.YYYY)]
$[DATE(DD-MMM-YYYY)]
$[DATE(ddd, MMM DD, YYYY hh:mm:ss A ZZ)]
```

- `$[TIME]`: The default time display for the current locale

Available custom formats:

```xquery
$[TIME(h:mm A)]
$[TIME(HH:mm)]
$[TIME(HH:mm:ss)]
```

## Inline Sniplets

Clippings introduced a new keyword in v7 which inlines another clipping's plain text before running placeholder replacements and pasting. This means basic placeholders like `$[NAME]` and counters like `#[COUNTER]` in the inlined sniplet will refer to the current sniplet rather than the one it came from. It will take the first, highest folder level clipping with the specified name and is not recursive.

- $[CLIPPING(Name)]: Copy the text from the first clipping found called Name

## Custom Placeholders

These placeholders can be edited each time a sniplet is pasted or sent to the clipboard. Clippings does not allow spaces in the placeholder name.

- `$[Custom]`: A blank text placeholder
- `$[Default{Text}]`: A text placeholder with a default value ('Text' in this case)
- `$[Select{Option 1|Option 2|Option 3}]`: A placeholder where specific options can be chosen from a list

## Counters

These placeholders will begin with a default value and automatically be incremented by 1 each time they are replaced. Since Clippings keeps track of these internally and does not save their initial or current values to a backup file, it is currently not possible to preserve them when moving backups between Sniplets and Clippings. The default and (once used at least once) current value can be set in the settings menu under Counters. Clippings does not allow spaces in the counter name.

- `#[COUNTER]`: A counter with the name 'COUNTER' (can be set to anything) which is replaced with and then adds one to its current value

# Enhanced Placeholders

These placeholders are not compatible with Clippings, but provide additional flexibility for those not going back and forth with Clippings. Except for the `PATH` keyword on its own, Clippings will generally skip over these completely rather than treat them as custom placeholders. Some things Sniplets understands that Clippings doesn't are:

- The automatically replaced keyword `PATH` and it's separator option
- Spaces in custom placeholder names, like `$[My Custom Field]`
- Input type specifiers in parentheses like `$[Time(time)]` (which will produce a time picker)
- Preset and fully customized date and time formats like `$[DATE(long)]` and `$[DATE(’YY G)]`
- The `SNIPLET` keyword used as an alternative to `CLIPPING` for inlining other sniplets recursively

## Basic Placeholders

These placeholders will be treated as custom placeholders in Clippings, unless they have a modifier in parentheses in which case they will be ignored.

- `$[PATH]`: Automaticaly replaced with the full path to the sniplet separated with a slash ('/')
- `$[PATH( > )]`: The full path to the sniplet separated with custom text (' > ' in this case)

## Date & Time Placeholders

The full, long, medium and short keywords can be used as shorthands to format dates & times in your browser's locale.

- `$[DATE(full)]`: Usually the full name of the day of the week followed by the day, month (or month, day) and year (ex. Wednesday, 15 May 2024)
- `$[DATE(long)]`: Usually the day, month and year with the full name of the month written out (ex. June 16, 2024)
- `$[DATE(medium)]`: Usually the day, month and year with the month name shortened (ex. 31 Dec 2024)
- `$[DATE(short)]`: Usually a numeric format that includes the day month and year (ex. 2024-11-27)

- `$[TIME(full)]`: Usually hours, minutes and seconds with the time zone name written out in full (ex. 16:21:59 Irish Standard Time)
- `$[TIME(long)]`: Usually hours, minutes and seconds with the current time zone offset (ex. 4:21 PM GMT+08:00)
- `$[TIME(medium)]`: Usually hours, minutes and seconds with the day period in case of 12-hour time (ex. 15:24:07)
- `$[TIME(short)]`: Usually just hours and minutes with the day period in case of 12-hour time (ex. 5:30 PM)

In addition, both DATE and TIME placeholders accept fully custom formatting strings loosely based on [Java's DateTimeFormatter](https://docs.oracle.com/javase/8/docs/api/java/time/format/DateTimeFormatter.html) with some adjustments to match Clippings custom strings. The following character replacements will be made with unknown characters being left as-is:

- ddd/dddd: weekday (short/full)
- MMM/MMMM: month name (short/full)
- Do: Ordinal date
- D/DD: numeric date (plain/padded)
- M/MM: numeric month (plain/padded)
- Y/YY/YYY/YYYY: numeric year (1/2/3/4 digits)
- G or GG/GGG: era (short/long)
- h/hh: 12-hour value (plain/padded)
- H/HH: 24-hour value (plain/padded)
- m/mm: minute (plain/padded)
- s/ss: second (plain/padded)
- S/SS/SSS: fractional seconds (1/2/3 digits)
- a/A: day period (lowercase/uppercase)
- Z/ZZ/ZZZ: time zone (short/Clippings-style offset/long)

## Inline Sniplets

In order to provide recursion so that placeholders can inline other placeholders, the keyword `SNIPLET` can be used with two options: either round or curly braces. The first functions like the `CLIPPING` keyword except that it's recursive, and the second allows for more advanced preprocessing.

- `$[SNIPLET(Name)]`: This will recursively inline the first sniplet found with the requested name, stopping in case of loopbacks; no additional processing will be done
- `$[SNIPLET{Name}]`: Instead of just inlining, the sniplet will be preprocessed before being embedded

Be careful about using the second form, as it will cause counters in the inline sniplet to be handled first and basic placeholders will refer to the inlined sniplet rather than the one called. With either style, custom placeholders will be confirmed all together once inlining has been completed.

## Custom Placeholders

A [valid input type](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/Input#input_types) can be specified in parentheses after the placeholder name and before the default value. If a custom type is specified along with a default value, the value must be valid for that type. These fields will always be ignored by Clippings.

- `$[Due by(time)]`: A custom type of placeholder (in this case a time picker)
- `$[Color(color){#FFF444}]`: A custom type of placeholder with a default value (in this case a color picker with #FFF444 selected)

## Counters

The default incrementation of 1 on each replacement can be changed with a custom value in brackets after the name of the counter. For example, if the same number is required multiple times in a snippet, all but the last instance can be set with an increment of 0. Negative numbers are also accepted. The current value of initialized counters can be managed in the settings menu under Counters > Manage. These fields will be ignored by Clippings

- `#[COUNTER(0)]`: Preserves the current value for the next instance
- `#[COUNTER(5)]`: Increments the current value by 5 after replacement
- `#[COUNTER(-1)]`: Decrements the current value by 1 after replacement
