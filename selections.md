Selections are always at the top of a page.  They contain the following:

* `title`: The title of the selection.
* `info`: The info of the selection, displayed beside it.
* `bigInfo`: A larger bit of information displayed at the bottom of the screen when you "hover over" this selection.

When you select a selection and press the enter/return key, Tamperer will return a number corresponding to the selection selected (The selections are ordered from 1 to n, in the order you put them in the table).

For example, if there are three selections and you press enter on the second, Tamperer will return `2`.

![Selection stuff](https://github.com/fatboychummy/Tamperer/blob/master/img/selections.png)

# Example

```
selections = {
  {
    title = "Selection 1",
    info = "Information 1",
    bigInfo = "Information for selection 1.  Will return 1 when selected."
  },
  {
    title = "Selection 2",
    info = "Information 2",
    bigInfo = "Information for selection 2.  Will return 2 when selected."
  }
}
```

![Selections Example](https://github.com/fatboychummy/Tamperer/blob/master/img/selectionsExample.png)

# Notes:

* Selections will not work properly on sub-pages, avoid using them there unless you manually handle sub-pages.

* What the selection returns is what the selection's position in the table is.  A selection in position `2` will always return `2`.

[Back to Menu Creation](MenuCreation)