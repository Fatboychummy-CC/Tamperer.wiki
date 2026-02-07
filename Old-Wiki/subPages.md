A sub-page is a page within a page.

You can select it, press enter, then you are brought to a new page.

A sub-page is set up exactly the same as a [normal menu](MenuCreation).

A sub-page, however, requires the following:

* `final`: The name of the very last selection.
  * This selection just returns you to the previous page.
  * Suggested:
    * "Go Back."
    * "Back."
    * "Previous."
    * "Return."

# Example
```
subPages = {
  {
    name = "Item 1",
    info = "Edit item 1",
    bigInfo = "Edit details for item 1",

    settings = {
      {
        setting = "myShop.items.item1.name",
        title = "Name",
        tp = "string",
        bigInfo = "Change the name for this item."
      },
      {
        setting = "myShop.items.item1.price",
        title = "Price",
        tp = "number",
        bigInfo = "Change the cost of this item."
      }
    },
    final = "Go Back."
  }
}
```

# Notes
* Selections don't work in sub-pages, don't use them!
* Sub-pages are good for organizing different settings!
  * For example, you could have all settings related to terminal colors in one sub-page, and all the settings related to terminal positions (for some sort of gui) in another sub-page.

[Back to Menu Creation](MenuCreation)