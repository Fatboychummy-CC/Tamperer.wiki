The colors table contains a list of foreground (text) and background colors.

# bg
Currently there is only one background color to edit.

* `main`: the main background color for the whole menu.

# fg
* `main`: The main color of text.
* `title`: The color of the title (very top of screen).
* `info`: The color of the short information (underneath the title).
* `listTitle`: For each item in the menu's `selections`/`settings`/`subPages`, it's title will be this color.
* `listInfo`: For each item in the menu's `selections`/`settings`/`subPages`, it's info will be this color.
* `bigInfo`: The color of the big information (at the bottom of the screen).
* `selector`: The color of the little arrow thing which you use to select different items in the menu.
* `arrowDisabled`: The color of the up/down indicators (which indicate if you can scroll the menu) when you cannot scroll in a direction.
* `arrowEnabled`: The color of the up/down indicators (which indicate if you can scroll the menu) when you can scroll in a direction.
* `input`: The color of text when the user is inputting.
* `error`: The color of text when there is a handled error (like in checking if a number with minimum setting is above the minimum).

# Example

```
colors = {
  bg = {
    main = "black",
  },
  fg = {
    main = "white",
    title = "yellow",
    info = "lightGray",
    listInfo = "gray",
    listTitle = "white",
    bigInfo = "lightGray",
    selector = "yellow",
    arrowDisabled = "gray",
    arrowEnabled = "white",
    input = "yellow",
    error = "red",
  }
}
```

![Colors Example](https://github.com/fatboychummy/Tamperer/blob/master/img/colors1.png)

# Pre-created Palettes for your laziness

To be continued...

# Notes
* While you must spell the table key as `colors`, you don't have to spell the colors themselves like that.  Both `"grey"` and `"gray"` will work.

[Back to Menu Creation](MenuCreation)