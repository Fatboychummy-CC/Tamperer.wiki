# The Basics
In this page, we will cover the basics of using Tamperer, including how to
create a basic menu, add settings to it, and display it to the user. This page
is intended for users who are new to Tamperer and want to get started quickly.
If you are looking for more advanced features or customization options, check
out the other pages in the wiki!

## Installation
To start using Tamperer, you need to install it! Crazy, I know. You can do this
by running the installer script, using the following command in your computer:

```
wget run https://raw.githubusercontent.com/Fatboychummy-CC/Tamperer/refs/heads/better/installer.lua
```

> [!IMPORTANT]
> Tamperer 2.0 requires `ccryptolib` for password hashing functionality. The
> installer will ask if you want to install it alongside Tamperer. If you choose
> not to install it, password-related features will not work.

**If you happen to forget to install `ccryptolib` (or decide later on you need**
**it), you can install it manually with the following command:**
```
wget run https://raw.githubusercontent.com/Fatboychummy-CC/etc-programs/refs/heads/main/installers/ccryptolib.lua
```

## Creating a Menu
To create a menu, you need to require the `tamperer` module and create a new
menu instance.

```lua
local tamperer = require("tamperer")
local menu = tamperer.new {
  title = "Main Menu",
  description = "A short description of the menu",
  colors = {
    -- Optional color overrides. See the Colors page for more details.
  }
}

-- ...
```

The important part here (and the only required field) is the `title`, which sets
the title of the menu. The `description` is a short description that is
displayed below the title. The `colors` field allows you to override the default
colors used in the menu. See the [Colors](Colors) page for more details on how
to customize the appearance of your menu.

## Adding Settings
Once you have created a menu, you can start adding settings to it. Tamperer
supports various types of settings, including booleans, numbers, strings, lists,
files, and more. To add a setting, you can use the appropriate `add_*` method on
the menu instance.

```lua
-- ...

menu:add_boolean("fullscreen", "Fullscreen", "Enable fullscreen mode", false)

-- ...
```

Note that all `add_*` methods take a unique identifier for the setting as the
first argument. This identifier is used to reference the setting later on, so
make sure it is unique within the menu.

The second argument is always the label displayed to the user, and the third
argument is a description that is shown when the setting is selected.

The remaining arguments depend on the type of setting you are adding. For a
boolean setting, the fourth argument is the default value (in this case,
`false`).

You can add as many settings as you want to the menu, and they will be displayed
in the order they were added. You can also add submenus to create a hierarchical
menu structure. See the [Submenus](Submenus) page for more details on how to
create submenus.

## Displaying the Menu
After you have added all the settings you want, you can display the menu to the
user by manually calling `menu:run()`. This will start the menu and allow the
user to interact with it. The menu will continue running until the user exits
it (by selecting an "exit"-type option, but you must implement this!) or the
program is terminated.

```lua
-- ...

menu:run()
```

## Full Example
Putting it all together, here is a complete example of a simple menu with a few
settings:

```lua
-- Require Tamperer, then create the main menu...
local tamperer = require("tamperer")

local snake_speed = 5
local snake_walls = true
local snake_difficulty = 1
local snake_gfx_color = true
local snake_gfx_snake_color = colors.green
local snake_gfx_food_color = colors.red

local menu = tamperer.new {
  title = "Snake Main Menu",
  description = "Welcome to Snake!"
}

-- Add the callback that actually runs the game.
menu:add_callback("play", "Play", "Start the game", function()
  -- Imagine the entire game of snake is implemented here
end)
-- Add a way to exit the game menu.
menu:add_exit("exit", "Exit", "Exit the game")


-- Let's add a sub-menu.
-- We'll make one for the settings for the game.
local settings_menu = tamperer.new {
  title = "Settings",
  description = "Configure the game settings"
}

-- Add some settings to the settings menu.
-- Note the first value is a unique identifier for the setting, which will be
-- used to reference the setting later on.
settings_menu:add_number("settings_speed", "Speed", "The speed of the snake", snake_speed, 1, 10)
settings_menu:add_boolean("settings_walls", "Walls", "Whether the snake dies when it hits the walls", snake_walls)
settings_menu:add_list("settings_difficulty", "Difficulty", "The difficulty level of the game", snake_difficulty, {"Easy", "Medium", "Hard"})
settings_menu:add_exit("settings_back", "Back", "Return to the main menu")

-- Now we add the settings submenu to the main menu as a submenu.
menu:add_submenu("settings", "Settings", "Configure the game settings", settings_menu)



-- And lets do another submenu for graphics settings, just for fun.
local graphics_menu = tamperer.new {
  title = "Graphics Settings",
  description = "Configure the graphics settings"
}

-- Let's add a bunch of settings to the graphics menu too.
graphics_menu:add_boolean("settings_gfx_color", "Color", "Whether to use color graphics", snake_gfx_color)
graphics_menu:add_color("settings_gfx_snake_color", "Snake Color", "The color of the snake", snake_gfx_snake_color)
graphics_menu:add_color("settings_gfx_food_color", "Food Color", "The color of the food", snake_gfx_food_color)
graphics_menu:add_exit("settings_gfx_back", "Back", "Return to the settings menu")

-- Next, we add the graphics submenu to the settings menu.
settings_menu:add_submenu("graphics", "Graphics", "Configure the graphics settings", graphics_menu)



-- Finally, we need a way to read when the values have changed. To do this, we
-- can set an on_change callback that will be called whenever a value is changed.
local function on_change(menu, selection)
  local label = selection.i_label
  local value = selection.value

  -- In this callback, you can check which setting was changed by checking the
  -- label of the selection. Then, you can update your program's variables
  -- accordingly.
  if label == "settings_speed" then
    snake_speed = value
  elseif label == "settings_walls" then
    snake_walls = value
  elseif label == "settings_difficulty" then
    snake_difficulty = value
  elseif label == "settings_gfx_color" then
    snake_gfx_color = value
    -- ... and so on for the rest of the settings
  end
end

-- We need to set it on all the menus that have settings.
-- Alternately, make a separate callback for each menu.
menu:set_on_change(on_change)
settings_menu:set_on_change(on_change)
graphics_menu:set_on_change(on_change)


-- Then, we're all set to display this menu to the user!
menu:run()
```