# Reference
This page provides a reference for all the methods and objects available in the
Tamperer library. Each method is listed with its signature, description, and
usage examples. Objects are listed with their properties and methods. This page
is intended to be a comprehensive reference for developers using Tamperer in
their programs. For more detailed explanations and guides on how to use these
methods and objects, please refer to the other pages in the wiki.

## Methods

### `tamperer.new(...)`
Creates a new menu instance with the given options.

**Arguments**
1. `options`: [TampererOptionsOverrides](#TampererOptionsOverrides) - A table of
  options to override the default menu settings.

**Returns:**
1. [Menu](#Menu) - A new menu instance.

#### Example
```lua
local tamperer = require("tamperer")
local menu = tamperer.new {
  title = "Main Menu",
  description = "A short description of the menu",
  colors = {
    -- Optional color overrides.
  }
}
```

### `menu:draw()`
Draws the menu on the screen. This method is called automatically when you run
the menu, but you can call it manually if you need to redraw the menu after
making changes to it.

#### Example
```lua
local tamperer = require("tamperer")
local menu = tamperer.new {
  title = "Main Menu",
  description = "A short description of the menu",
  colors = {
    -- Optional color overrides.
  }
}

menu:draw()
```

### `menu:select()`
Selects the currently highlighted option. This method is called automatically
when the running via [`menu:run()`](#menu-run) when the user presses the enter
or spacebar key, but you can call it manually if you want to programmatically
select an option.

#### Example
```lua
local tamperer = require("tamperer")
local menu = tamperer.new {
  title = "Main Menu",
  description = "A short description of the menu",
  colors = {
    -- Optional color overrides.
  }
}

menu.state.selected_index = 5
menu.state.scroll_offset = 3

menu:draw()
menu:select() -- Selects the 8th option (index 5 + scroll offset 3)
```

### `menu:run()`
Runs the menu, allowing the user to interact with it. This method will block
until the user exits the menu (by selecting an "exit"-type option, but you must
implement this!) or the program is terminated.

#### Example
```lua
local tamperer = require("tamperer")
local menu = tamperer.new {
  title = "Main Menu",
  description = "A short description of the menu",
  colors = {
    -- Optional color overrides.
  }
}

-- <add some options here>

menu:run()
```

### `menu:add_number(...)`
Adds a number selection to the menu.

**Arguments**
1. `i_label`: A unique internal label for the selection, used for referencing it
  programmatically.
2. `display_label`: The label displayed to the user, or a function that returns it
  based on the current state of the selection object.
3. `description`: The description shown when the selection is highlighted, or a
  function that returns it based on the current state of the selection object.
4. `default`: The default value for the number selection.
5. `min`: (Optional) The minimum value for the number selection.
6. `max`: (Optional) The maximum value for the number selection.

**Returns**
1. [TampererSelection.Number](#TampererSelectionNumber) - The newly added number
  selection.




## Objects