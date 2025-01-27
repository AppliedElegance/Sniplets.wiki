A variety of placeholders can be used as replacement fields when pasting or sending sniplets to the clipboard. For Clippings compatibility, including `[NUSUBST]` at the beginning of the sniplet's name will disable processing placeholders and will paste them as is.

# Clippings Compatibility

All [Clippings placeholders](https://aecreations.io/clippings/placeholders.php) are fully supported and behave the same way in Sniplets. Additional placeholders and flexibility are provided for those not going back and forth with Clippings. Except for the `PATH` keyword on its own, Clippings will generally skip over any placeholders using the enhanced style completely rather than treat them as custom placeholders. Some things Sniplets understands that Clippings doesn't are:

- The automatically replaced keyword `PATH` and it's separator option
- The `SNIPLET` keyword used as an alternative to `CLIPPING` for inlining other sniplets recursively
- Spaces in custom placeholder names, like `$[My Custom Field]`
- Input type specifiers in parentheses like `$[Time(time)]` (which will produce a time picker)
- Preset and fully customized date and time formats like `$[DATE(long)]` and `$[DATE(’YY G)]`

# Basic Placeholders

These placeholders are replaced automatically.

- `$[NAME]`: The name of the sniplet as shown in the list
- `$[FOLDER]`: The name of the folder containing the sniplet
- `$[HOSTAPP]`: The application name (Edge or Chrome) and version of your browser
- `$[UA]`: The full User Agent string your browser uses to identify itself
- `$[PATH]`: Automatically replaced with the full path to the sniplet separated with a slash ('/')
- `$[PATH( > )]`: The full path to the sniplet separated with custom text (' > ' in this case)

> [!WARNING]
> Clippings will treat `$[PATH]` as a custom placeholder and `$[PATH( > )]` as plain text.

# Date & Time Placeholders

These placeholders will be replaced with the date recorded when pasting or sending to clipboard:

- `$[DATE]`: The default date display for the current locale
- `$[DATE(YYYY-MM-DD)]`: The current date with a specified formatting string (ex. here: 2024-11-27)
- `$[DATE(full)]`: Usually the full name of the day of the week followed by the day, month (or month, day) and year (ex. Wednesday, 15 May 2024)
- `$[DATE(long)]`: Usually the day, month and year with the full name of the month written out (ex. June 16, 2024)
- `$[DATE(medium)]`: Usually the day, month and year with the month name shortened (ex. 31 Dec 2024)
- `$[DATE(short)]`: Usually a numeric format that includes the day month and year (ex. 16/1/2025)

> [!WARNING]
> Clippings only understands the following custom formats:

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

These placeholders will be replaced with the time recorded when pasting or sending to clipboard:

- `$[TIME]`: The default time display for the current locale
- `$[TIME(HH:mm:ss.SSS)]`: The current time with a specified formatting string (ex. here: 09:44:13.076)
- `$[TIME(full)]`: Usually hours, minutes and seconds with the time zone name written out in full (ex. 16:21:59 Irish Standard Time)
- `$[TIME(long)]`: Usually hours, minutes and seconds with the current time zone offset (ex. 4:21 PM GMT+08:00)
- `$[TIME(medium)]`: Usually hours, minutes and seconds with the day period in case of 12-hour time (ex. 15:24:07)
- `$[TIME(short)]`: Usually just hours and minutes with the day period in case of 12-hour time (ex. 5:30 PM)

> [!WARNING]
> Clippings only understands the following custom formats:

```xquery
$[TIME(h:mm A)]
$[TIME(HH:mm)]
$[TIME(HH:mm:ss)]
```

> [!TIP]
> If you don't need to maintain Clippings compatibility, both DATE and TIME placeholders accept fully custom formatting strings loosely based on [Java's DateTimeFormatter](https://docs.oracle.com/javase/8/docs/api/java/time/format/DateTimeFormatter.html) with some adjustments to match Clippings custom strings.
> 
> The following character replacements will be made with unknown characters being left as-is:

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

# Inline Sniplets

Clippings introduced a new keyword in v7 which inlines another clipping's plain text before running placeholder replacements and pasting. This means basic placeholders like `$[NAME]` and counters like `#[COUNTER]` in the inlined sniplet will be handled as part of the current sniplet rather than the one it came from. It will take the first, highest folder level clipping with the specified name and is not recursive.

- `$[CLIPPING(Name)]`: Copy the text content of the first sniplet found named with the requested *Name* into the placeholder's position before processing and inserting the sniplet

In order to provide recursion so that placeholders can inline other placeholders, the keyword `SNIPLET` can instead be used with two options: either round or curly braces. The first functions like the `CLIPPING` keyword except that it's recursive, and the second allows for more advanced pre-processing.

- `$[SNIPLET(Name)]`: Recursively inline the plain text content of the first sniplet found with the requested *Name*, stopping in case of loopbacks
- `$[SNIPLET{Name}]`: Fully process the first sniplet found with the requested *Name*, replacing the placeholder with the result

> [!WARNING]
> Be careful about using the second form with curly braces, as it will cause counters in the inline sniplet to be handled first and basic placeholders will refer to the inlined sniplet rather than the one called. To prevent multiple prompts, however, custom placeholders will only be confirmed once all other processing is completed.

# Custom Placeholders

These placeholders can be edited each time a sniplet is pasted or sent to the clipboard. A default value or list to pick from can be included in curly braces (`{}`). If clippings compatibility is not needed, a [valid input type](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/Input#input_types) can be specified in parentheses after the placeholder name and before the default value. If a default value is specified along with a custom type, the value must be valid for that type.

- `$[Custom]`: A blank text placeholder
- `$[Default{Text}]`: A text placeholder with a default value ('Text' in this case)
- `$[Select{Option 1|Option 2|Option 3}]`: A placeholder where specific options can be chosen from a list
- `$[Due by(time)]`: A custom type of placeholder (in this case a time picker)
- `$[Color(color){#FFF444}]`: A custom type of placeholder with a default value (in this case a color picker with #FFF444 selected)

> [!WARNING]
> Clippings only allows uppercase letters (A-Z), lowercase letters (a-z), numbers (0-9) and underscores (_) in the placeholder name. It also does not understand custom types like the above *time* and *color* pickers. Any placeholders not following these rules (like those with spaces or custom types) will be treated as plain text and skipped when exported to Clippings.

# Counters

These placeholders will begin with a default value and automatically be incremented by 1 each time they are replaced. The increment can be controlled by adding a custom value in brackets after the name of the counter. The current value of initialized counters can be managed in the settings menu under *Counters > Manage*.

- `#[COUNTER]`: A counter with the name *COUNTER* which is replaced with its current value and then increased by 1
- `#[COUNTER(0)]`: A counter with the name *COUNTER* which is replaced with its current value and then increased by the number in parentheses (0, or no increment, in this case)

> [!TIP]
> Any positive or negative real number, including decimal numbers, are accepted for incrementation. If you want a counter to start with 0.1 and increment by 0.1 each time, add `$[i(0.1)]` to your sniplet and copy it to clipboard, then open counter management and set the current value of *i* to 0.1.

> [!IMPORTANT]
> Sniplets increments counters the same way as Clippings: each time it's encountered. This means if a counter appears twice in a sniplet, it will be incremented twice each time the sniplet is used. The ability to control incrementation was implemented to overcome this. By adding `(0)` to all instances except the last, the same number will be used throughout the sniplet and incremented once per sniplet use instead.

> [!WARNING]
> Since Clippings keeps track of counters internally and does not save their initial or current values to backup files, it is currently not possible to preserve them when moving backups between Clippings and Sniplets. Clippings also does not allow spaces in the counter name.
