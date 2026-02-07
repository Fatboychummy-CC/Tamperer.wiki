# How to Create a Menu

First you need to download, then require the [`display.lua`](https://github.com/Fatboychummy-CC/Tamperer/blob/master/display.lua) (or alternatively, the [`minified.lua`](https://github.com/Fatboychummy-CC/Tamperer/blob/master/minified.lua)) file.

You can run one of the following commands in the shell to download the unminified or minified version:

### Unminified:
```
wget https://raw.githubusercontent.com/Fatboychummy-CC/Tamperer/master/display.lua
```

### Minified:
```
wget https://raw.githubusercontent.com/Fatboychummy-CC/Tamperer/master/minified.lua display.lua
```

You can then require the files via the `require` function or the `os.loadAPI` function.  It is recommended to use `require`.

Tamperer returns a single function (not within a table, just the function itself), so once you have loaded it, simply calling `tamperer(table:menu)` will work.

`require`:
```
local tamperer = require("path.to.file")

tamperer(table:menu)
```

`os.loadAPI`:
```
os.loadAPI("tamperer") -- Assuming you named the file `tamperer`

tamperer(table:menu)
```

## The Basics

Tamperer expects a table filled with certain values to be passed to it.  This can be done either via manually typing it in your program, or creating a separate "config" file which you can load and then pass to Tamperer.

Each page requires:
* `name`: The name of the page, displayed at the top.
* `info`: The page information, displayed below the title.
* `bigInfo`: A longer information, shown when you select the page if the page is a sub-page.
  * Not displayed for the root level page, but required anyhow.  Leave as "" to save space or something.
* [`colors`](colors): Most of the GUI is fully color-able (Only the root-level page needs this).
  * currently the table must be named `colors`, however both spellings work for the colors themselves
    * ie: "grey" and "gray" both work.
* `platform`: The platform the menu is designed for (Only the root-level page needs this).
  * Allows `turtle`, `computer`, and `pocket`.
* `final`: The display name of the final item (Usually used for "return to home" or etc).

![Name and Info](https://github.com/Fatboychummy-CC/Tamperer/blob/master/img/pagenameinfo.png)

Each page should have at least one of the following:

* [Selections](selections): Things you can select by pressing enter.
* [Settings](settings): A setting you can change.
* [Sub-Pages](subPages): A page you can navigate to by selecting it.

### Basic layout

```
{
  name = "Page name",
  info = "Page info",
  bigInfo = "Long string of text explaining the page",
  colors = {
    ...
  },
  platform = "computer",
  selections = {
    ...
  },
  settings = {
    ...
  },
  subPages = {
    ...
  },
  final = "Exit"
}
```

## Table Layout

See [Examples](examples) for ideas on how the completed table with everything included should look.

## Notes
* Certain keys, like `name`, or `info` have a maximum length that differs depending on what platform you are using Tamperer on.
