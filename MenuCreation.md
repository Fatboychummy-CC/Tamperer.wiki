# How to Create a Menu

## The Basics

Tamperer expects a table filled with certain values to be passed to it.  This can be done either via manually typing it in your program, or creating a separate "config" file which you can load and then pass to Tamperer.

Each page requires:
* `name`: The name of the page, displayed at the top.
* `info`: The page information, displayed below the title.
* `bigInfo`: A longer information, shown when you select the page if the page is a sub-page.
* Some [colors](colors): Most of the GUI is fully color-able (Only the root-level page needs this).
* `platform`: The platform the menu is designed for (Only the root-level page needs this).
  * Allows `turtle`, `computer`, and `pocket`.

Each page should have at least one of the following:

* [Selections](selections): Things you can select by pressing enter.
* [Settings](settings): A setting you can change.
* [Sub-Pages](subPages): A page you can navigate to by selecting it.

## Table Layout

See [Examples](examples) for ideas on how the completed table with everything included should look.