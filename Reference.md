# Reference
This page provides a reference for all the methods and objects available in the
Tamperer library. Each method is listed with its signature, description, and
usage examples. Objects are listed with their properties and methods. This page
is intended to be a comprehensive reference for developers using Tamperer in
their programs. For more detailed explanations and guides on how to use these
methods and objects, please refer to the other pages in the wiki.

## Methods

### `tamperer.new(...)`
```lua
tamperer.new(options: TampererOptionsOverrides) -> Tamperer
```
Creates a new menu instance with the given options.

**Arguments**
1. `options`: [TampererOptionsOverrides](#TampererOptions) - A table of
  options to override the default menu settings. Note that the overrides means
  not all fields are required (only `title` is required).

**Returns:**
1. [Tamperer](#Tamperer) - A new tamperer menu instance.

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
```lua
menu:draw() -> nil
```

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
```lua
menu:select() -> nil
```
Selects the currently highlighted option. This method is called automatically
when the running via [`menu:run()`](#menurun) when the user presses the enter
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
```lua
menu:run() -> nil
```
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
```lua
menu:add_number(i_label: string, display_label: string|TampererStringGetter, description: string|TampererStringGetter, default: number, minimum?: number, maximum?: number) -> TampererSelection.Number
```
Adds a number selection to the menu.

**Arguments**
1. `i_label`: A unique internal label for the selection, used for referencing it
  programmatically.
2. `display_label`: The label displayed to the user, or a function that returns it
  based on the current state of the selection object.
3. `description`: The description shown when the selection is highlighted, or a
  function that returns it based on the current state of the selection object.
4. `default`: The default value for the number selection.
5. `minimum`: (Optional) The minimum value for the number selection.
6. `maximum`: (Optional) The maximum value for the number selection.

**Returns**
1. [TampererSelection.Number](#TampererSelectionNumber) - The newly added number
  selection.

#### Example
```lua
local tamperer = require("tamperer")
local menu = tamperer.new {
  title = "Settings",
  description = "Adjust the settings below"
}

menu:add_number("volume", "Volume", "Adjust the volume level", 50, 0, 100)
```

### `menu:add_string(...)`
```lua
menu:add_string(i_label: string, display_label: string|TampererStringGetter, description: string|TampererStringGetter, default: string, long: boolean, minimum_length?: integer, maximum_length?: integer) -> TampererSelection.String
```
Adds a string selection to the menu.

**Arguments**
1. `i_label`: A unique internal label for the selection, used for referencing it
  programmatically.
2. `display_label`: The label displayed to the user, or a function that returns
  it based on the current state of the selection object.
3. `description`: The description shown when the selection is highlighted, or a
  function that returns it based on the current state of the selection object.
4. `default`: The default value for the string selection.
5. `long`: A boolean indicating whether the string selection should be treated
  as a long input. If `true`, Tamperer will provide a running `edit` session
  for the selection, allowing the user to input a long/multiline string.
6. `minimum_length`: (Optional) The minimum length for the string selection.
7. `maximum_length`: (Optional) The maximum length for the string selection.

**Returns**
1. [TampererSelection.String](#TampererSelectionString) - The newly added string
  selection.

#### Example
```lua
local tamperer = require("tamperer")
local menu = tamperer.new {
  title = "Settings",
  description = "Adjust the settings below"
}

menu:add_string("username", "Username", "Enter your username", "Player", false, 3, 16)
menu:add_string("bio", "Bio", "Write a short bio about yourself", "Hello! I'm a ComputerCraft player.", true, 0, 1000)
```

### `menu:add_boolean(...)`
```lua
menu:add_boolean(i_label: string, display_label: string|TampererStringGetter, description: string|TampererStringGetter, default: boolean) -> TampererSelection.Boolean
```
Adds a boolean selection to the menu.

**Arguments**
1. `i_label`: A unique internal label for the selection, used for referencing it
  programmatically.
2. `display_label`: The label displayed to the user, or a function that returns
  it based on the current state of the selection object.
3. `description`: The description shown when the selection is highlighted, or a
  function that returns it based on the current state of the selection object.
4. `default`: The default value for the boolean selection.

**Returns**
1. [TampererSelection.Boolean](#TampererSelectionBoolean) - The newly added boolean
  selection.

#### Example
```lua
local tamperer = require("tamperer")
local menu = tamperer.new {
  title = "Settings",
  description = "Adjust the settings below"
}

menu:add_boolean("fullscreen", "Fullscreen", "Enable fullscreen mode", false)
```

### `menu:add_list(...)`
```lua
menu:add_list(i_label: string, display_label: string|TampererStringGetter, description: string|TampererStringGetter, options: string[], default_index: integer) -> TampererSelection.List
```
Adds a list selection to the menu.

**Arguments**
1. `i_label`: A unique internal label for the selection, used for referencing it
  programmatically.
2. `display_label`: The label displayed to the user, or a function that returns
  it based on the current state of the selection object.
3. `description`: The description shown when the selection is highlighted, or a
  function that returns it based on the current state of the selection object.
4. `options`: An array of strings representing the options for the list selection.
5. `default_index`: The default index for the list selection.

**Returns**
1. [TampererSelection.List](#TampererSelectionList) - The newly added list selection.

#### Example
```lua
local tamperer = require("tamperer")
local menu = tamperer.new {
  title = "Settings",
  description = "Adjust the settings below"
}

menu:add_list("difficulty", "Difficulty", "Select the difficulty level", {"Easy", "Medium", "Hard"}, 1)
```

### `menu:add_callback(...)`
```lua
menu:add_callback(i_label: string, display_label: string|TampererStringGetter, description: string|TampererStringGetter, callback: fun(self: Tamperer, selection: TampererSelection.Callback)) -> TampererSelection.Callback
```
Adds a callback selection to the menu. Selecting this option will call the provided
callback function.

**Arguments**
1. `i_label`: A unique internal label for the selection, used for referencing it
  programmatically.
2. `display_label`: The label displayed to the user, or a function that returns
  it based on the current state of the selection object.
3. `description`: The description shown when the selection is highlighted, or a
  function that returns it based on the current state of the selection object.
4. `callback`: A function that will be called when the selection is selected. The
  function will receive the menu instance and the selection object as arguments.

**Returns**
1. [TampererSelection.Callback](#TampererSelectionCallback) - The newly added callback selection.

#### Example
```lua
local tamperer = require("tamperer")
local menu = tamperer.new {
  title = "Main Menu",
  description = "Welcome to the main menu!"
}

menu:add_callback("play", "Play", "Start the game", function(self, selection)
  print("Play selected!")
  -- Start the game here
end)
```

### `menu:add_submenu(...)`
```lua
menu:add_submenu(i_label: string, display_label: string|TampererStringGetter, description: string|TampererStringGetter, submenu: Tamperer, precallback: fun(self: Tamperer, selection: TampererSelection.Submenu)?) -> TampererSelection.Submenu
```
Adds a submenu selection to the menu. Selecting this option will open the provided
submenu (calls the submenu's [`run`](#menu-run) method). You can optionally supply a
callback that will run before the menu is selected.

**Arguments**
1. `i_label`: A unique internal label for the selection, used for referencing it
  programmatically.
2. `display_label`: The label displayed to the user, or a function that returns
  it based on the current state of the selection object.
3. `description`: The description shown when the selection is highlighted, or a
  function that returns it based on the current state of the selection object.
4. `submenu`: A [Tamperer](#Tamperer) instance representing the submenu to open when
  the selection is selected.
5. `precallback`: A callback to call before running the menu. Can be used to 
  populate the menu before it is used.

**Returns**
1. [TampererSelection.Submenu](#TampererSelectionSubmenu) - The newly added submenu selection.

#### Example
```lua
local tamperer = require("tamperer")
local main_menu = tamperer.new {
  title = "Main Menu",
  description = "Welcome to the main menu!"
}

local settings_menu = tamperer.new {
  title = "Settings",
  description = "Adjust the settings below"
}

main_menu:add_submenu("settings", "Settings", "Adjust the settings", settings_menu)
```

### `menu:add_password(...)`
```lua
menu:add_password(i_label: string, display_label: string|TampererStringGetter, description: string|TampererStringGetter, no_hash: boolean?, password_options: TampererPasswordOptions?) -> TampererSelection.Password|TampererSelection.PasswordNoHash
```
> [!NOTE]
> Requires `ccryptolib`.

Adds a password selection to the menu. This selection allows the user to input a
password, which can optionally be hashed using the `ccryptolib` library.

**Arguments**
1. `i_label`: A unique internal label for the selection, used for referencing it
  programmatically.
2. `display_label`: The label displayed to the user, or a function that returns
  it based on the current state of the selection object.
3. `description`: The description shown when the selection is highlighted, or a
  function that returns it based on the current state of the selection object.
4. `no_hash`: A boolean indicating whether the password should be stored as plain
  text (`true`) or hashed using `ccryptolib` (`false`). If `false` (or not
  provided), the password will be hashed and stored in the selection as an
  [TampererSelection.Password.Hashed](#TampererSelectionPasswordHashed) object.
5. `password_options`: (Optional) A [TampererPasswordOptions](#TampererPasswordOptions)
  object specifying the options for password hashing and requirements.

**Returns**
1. [TampererSelection.Password](#TampererSelectionPassword) if `no_hash` is `false` or not provided, or
  [TampererSelection.PasswordNoHash](#TampererSelectionPasswordNoHash) if `no_hash` is `true`.

#### Example
```lua
local tamperer = require("tamperer")
local menu = tamperer.new {
  title = "Settings",
  description = "Adjust the settings below"
}

menu:add_password("admin_password", "Admin Password", "Set the admin password", false, {
  hashing = {
    iterations = 500,
    salt_length = 32,
  },
  requirements = {
    minimum_length = 8,
    require_uppercase = true,
    require_number = true,
    require_special = true,
    disallowed_characters = {"%"},
  }
})
```

### `menu:add_password_protected_callback(...)`
```lua
menu:add_password_protected_callback(i_label: string, display_label: string|TampererStringGetter, description: string|TampererStringGetter, callback: fun(self: Tamperer), password_options: TampererPasswordOptions?) -> TampererSelection.PasswordCallback
```
> [!NOTE]
> Requires `ccryptolib`.

Adds a password-protected callback selection to the menu. Selecting this option
will prompt the user to enter a password, and if the entered password is correct,
the provided callback function will be called.

You must supply a hashed password and salt via the `result.value` property.

**Arguments**
1. `i_label`: A unique internal label for the selection, used for referencing it
  programmatically.
2. `display_label`: The label displayed to the user, or a function that returns
  it based on the current state of the selection object.
3. `description`: The description shown when the selection is highlighted, or a
  function that returns it based on the current state of the selection object.
4. `callback`: A function that will be called when the correct password is entered.
  The function will receive the menu instance as an argument.
5. `password_options`: (Optional) A [TampererPasswordOptions](#TampererPasswordOptions)
  object specifying the options for password hashing and requirements.

**Returns**
1. [TampererSelection.PasswordCallback](#TampererSelectionPasswordCallback) -
  The newly added password-protected callback selection.

#### Example
```lua
local tamperer = require("tamperer")
local menu = tamperer.new {
  title = "Admin Menu",
  description = "Welcome to the admin menu!"
}

local ppc = menu:add_password_protected_callback("secret_option", "Secret Option", "This option is password-protected", function(self)
  print("Secret option selected!")
  -- Perform the secret action here
end, {
  hashing = {
    iterations = 500,
    salt_length = 32,
  },
  requirements = {
    minimum_length = 8,
    require_uppercase = true,
    require_number = true,
    require_special = true,
    disallowed_characters = {"%"},
  }
})

ppc.value = {
  hash = "hashed_password_here",
  salt = "salt_here"
}
```

### `menu:add_file(...)`
```lua
menu:add_file(i_label: string, display_label: string|TampererStringGetter, description: string|TampererStringGetter, default: string) -> TampererSelection.File
```
Adds a file selection to the menu. This selection allows the user to select a file
from the computer's filesystem. The value of the selection will be the path to
the selected file.

**Arguments**
1. `i_label`: A unique internal label for the selection, used for referencing it
  programmatically.
2. `display_label`: The label displayed to the user, or a function that returns
  it based on the current state of the selection object.
3. `description`: The description shown when the selection is highlighted, or a
  function that returns it based on the current state of the selection object.
4. `default`: The default file path for the selection.

**Returns**
1. [TampererSelection.File](#TampererSelectionFile) - The newly added file selection.

#### Example
```lua
local tamperer = require("tamperer")
local menu = tamperer.new {
  title = "Settings",
  description = "Adjust the settings below"
}

menu:add_file("config_file", "Config File", "Select the configuration file to use", "data/config.txt")
```

### `menu:add_color(...)`
```lua
menu:add_color(i_label: string, display_label: string|TampererStringGetter, description: string|TampererStringGetter, default: number) -> TampererSelection.Color
```
Adds a color selection to the menu. This selection allows the user to select a
color by typing in its name or its integer code. The value of the selection will
be the integer code of the selected color.

**Arguments**
1. `i_label`: A unique internal label for the selection, used for referencing it
  programmatically.
2. `display_label`: The label displayed to the user, or a function that returns
  it based on the current state of the selection object.
3. `description`: The description shown when the selection is highlighted, or a
  function that returns it based on the current state of the selection object.
4. `default`: The default color for the selection, specified as an integer code.
  For example, `colors.red` or `1`.

**Returns**
1. [TampererSelection.Color](#TampererSelectionColor) - The newly added color selection.

#### Example
```lua
local tamperer = require("tamperer")
local menu = tamperer.new {
  title = "Settings",
  description = "Adjust the settings below"
}

menu:add_color("background_color", "Background Color", "Select the background color", colors.black)
```

### `menu:add_exit(...)`
```lua
menu:add_exit(i_label: string, display_label: string|TampererStringGetter, description: string|TampererStringGetter) -> TampererSelection.Exit
```
Adds an exit option to the menu. Selecting it will exit the menu. If this is a
submenu, it will return to the parent menu.

**Arguments**
1. `i_label`: A unique internal label for the selection, used for referencing it
  programmatically.
2. `display_label`: The label displayed to the user, or a function that returns
  it based on the current state of the selection object.
3. `description`: The description shown when the selection is highlighted, or a
  function that returns it based on the current state of the selection object.

**Returns**
1. [TampererSelection.Exit](#TampererSelectionExit) - The newly added exit selection.

#### Example
```lua
local tamperer = require("tamperer")
local menu = tamperer.new {
  title = "Main Menu",
  description = "Welcome to the main menu!"
}

menu:add_exit("exit", "Exit", "Exit the menu")
```

### `menu:set_on_change(...)`
```lua
menu:set_on_change(callback: fun(self: Tamperer, selection: TampererSelection)) -> nil
```
Sets a callback function that will be called whenever a selection's value is
changed. The callback function will receive the menu instance and the selection
object that was changed as arguments.

**Arguments**
1. `callback`: A function that will be called when a selection's value is changed.

#### Example
```lua
local tamperer = require("tamperer")
local menu = tamperer.new {
  title = "Settings",
  description = "Adjust the settings below"
}

menu:set_on_change(function(self, selection)
  print("Selection " .. selection.i_label .. " changed to " .. tostring(selection.value))
end)
```

### `menu:clear()`
```lua
menu:clear() -> nil
```
Removes all selections from the menu.

### `menu:remove(...)`
```lua
menu:remove(i_label: string) -> nil
```
Removes a selection from the menu based on its internal label.

**Arguments**
1. `i_label`: The internal label of the selection to remove.

#### Example
```lua
local tamperer = require("tamperer")
local menu = tamperer.new {
  title = "Settings",
  description = "Adjust the settings below"
}

menu:add_number("volume", "Volume", "Adjust the volume level", 50, 0, 100)
menu:add_boolean("fullscreen", "Fullscreen", "Enable fullscreen mode", false)

-- Later on, we want to remove the fullscreen option for some reason.
menu:remove("fullscreen")
```

### `menu:get_selection(...)`
```lua
menu:get_selection(i_label: string) -> TampererSelection?
```
Gets a selection from the menu based on its internal label.

**Arguments**
1. `i_label`: The internal label of the selection to get.

**Returns**
1. The selection object with the given internal label, or `nil` if no such
  selection exists.

#### Example
```lua
local tamperer = require("tamperer")
local menu = tamperer.new {
  title = "Settings",
  description = "Adjust the settings below"
}

menu:add_number("volume", "Volume", "Adjust the volume level", 50, 0, 100)

-- ...

local volume_selection = menu:get_selection("volume")
if volume_selection then
  print("Current volume: " .. volume_selection.value)
end
```

## Objects

### `Tamperer`
This object represents a menu instance. It has properties for the menu's options,
state, and selections, as well as methods for adding selections, running the menu,
and more. See the [Methods](#methods) section for more details on the available methods.

**Properties**
- `options` ([TampererOptions](#TampererOptions)) - The options for the menu,
  including title, description, colors, etc.
- `selections` ([TampererSelection](#TampererSelection)[]) - An array of the selections in the menu.
- `state` ([TampererState](#TampererState)) - The current state of the menu, including selected
  index, scroll offset, etc.

### `TampererOptions`
This object represents the options for a menu, including title, description,
colors, and other settings that affect the appearance and behavior of the menu.

**Properties**
- `title` (string) - The title of the menu, displayed at the top.
- `description` (string) - A short description displayed below the title.
- `colors` ([TampererColors](#TampererColors)) - An object containing color settings for the menu.

### `TampererColors`
This object represents the color settings for a menu. Each property corresponds
to a different element of the menu, such as the background, text, highlight, etc.
Each property should be set to a valid ComputerCraft color code (e.g., `colors.red`
or `1`).

**Properties**
- `title` ([TampererGenericOptionColors](#TampererGenericOptionColors)) - Colors for the menu title.
- `description` ([TampererGenericOptionColors](#TampererGenericOptionColors)) - Colors for the menu description.
- `selection_arrow` ([TampererGenericOptionColors](#TampererGenericOptionColors)) - Colors for the selection arrow.
- `arrows_off` ([TampererGenericOptionColors](#TampererGenericOptionColors)) - Colors for the scroll arrows when they are disabled.
- `arrows_on` ([TampererGenericOptionColors](#TampererGenericOptionColors)) - Colors for the scroll arrows when they are enabled.
- `selected` ([TampererGenericOptionColors](#TampererGenericOptionColors)) - Colors for the selected option.
- `unselected` ([TampererGenericOptionColors](#TampererGenericOptionColors)) - Colors for the unselected options.
- `selection_description` ([TampererGenericOptionColors](#TampererGenericOptionColors)) - Colors for the description of the selected option.
- `popup_border` ([TampererGenericOptionColors](#TampererGenericOptionColors)) - Colors for the border of popup dialogs (e.g., the long string input dialog).
- `tree_view_deeper` ([TampererGenericOptionColors](#TampererGenericOptionColors)) - Colors for the arrow indicator of deeper levels in the tree view.
- `body_bg` (integer) - The background color for the body of the menu (the area behind the options).

### `TampererGenericOptionColors`
This object represents the color settings for a specific element of the menu,
containing only fg and bg properties.

**Properties**
- `fg` (integer) - The foreground color for the element.
- `bg` (integer) - The background color for the element.

### `TampererSelection`
This object represents a selection in the menu. Each selection has a type (e.g.,
"number", "string", "boolean", etc.) and a value that corresponds to the type. The
selection object also contains properties for the internal label, display label, and
description.

**Properties**
- `i_label` (string) - The unique internal label for the selection, used for referencing it programmatically.
- `display_label` (string|[TampererStringGetter](#TampererStringGetter)) - The label displayed to the user, or a function that returns it based on the current state of the selection object.
- `description` (string|[TampererStringGetter](#TampererStringGetter)) - The description shown when the selection is highlighted, or a function that returns it based on the current state of the selection object.
- `type` (string) - The type of the selection (e.g., "number", "string", "boolean", etc.).
- `value` (any) - The value of the selection, which depends on the type.
- `display_value` (string) - A string representation of the selection's value, used for display purposes. This is set automatically during the draw cycle.

### `TampererStringGetter`
This is a function type that can be used for the `display_label` and `description`
properties of a selection. It allows you to provide a function that returns a string
based on the current state of the selection object, which can be useful for dynamic
labels and descriptions that change based on the selection's value or other factors.

**Arguments**
1. `self`: The selection object for which the display label or description is being generated.

**Returns**
1. A string that will be used as the display label or description for the selection.

### `TampererState`
This object represents the current state of the menu, including which option is
currently selected, the scroll offset, and other properties that affect the menu's
behavior.

**Properties**
- `selected_index` (integer) - The index of the currently selected option.
- `scroll_offset` (integer) - The current scroll offset for the options list.

### `TampererSelection.List`
This object is a selection of type "list", and contains a list of options.

Sub-object of [`TampererSelection`](#TampererSelection).

**Properties**
- `options` (string[]) - An array of strings representing the options for the list selection

### `TampererSelection.Number`
This object is a selection of type "number", and contains properties specific to
number selections.

Sub-object of [`TampererSelection`](#TampererSelection).

**Properties**
- `minimum` (number?) - The minimum value for the number selection.
- `maximum` (number?) - The maximum value for the number selection.

### `TampererSelection.String`
This object is a selection of type "string", and contains properties specific to
string selections.

Sub-object of [`TampererSelection`](#TampererSelection).

**Properties**
- `type` ("string"|"longstring") - The type of string selection, either "string" for a single-line input or "longstring" for a multi-line input.
- `minimum_length` (integer?) - The minimum length for the string selection.
- `maximum_length` (integer?) - The maximum length for the string selection.

### `TampererSelection.Callback`
This object is a selection of type "callback", and contains properties specific to
callback selections.

Sub-object of [`TampererSelection`](#TampererSelection).

**Properties**
- `value` (fun(self: Tamperer, selection: TampererSelection.Callback) -> nil) - The callback function that will be called when the selection is selected. The function will receive the menu instance and the selection object as arguments.

### `TampererSelection.Password`
This object is a selection of type "password", and contains properties specific to
password selections.

Sub-object of [`TampererSelection`](#TampererSelection).

**Properties**
- `value` ([TampererSelection.Password.Hashed](#TampererSelectionPasswordHashed)) - The value of the password selection, which is a hashed password object containing the hash and salt.
- `password_options` ([TampererPasswordOptions](#TampererPasswordOptions)) - The options for password hashing and requirements used for this selection.

#### `TampererSelection.Password.Hashed`
This object represents a hashed password, containing the hash and salt.

**Properties**
- `hash` (string) - The hashed password.
- `salt` (string) - The salt used for hashing the password.

### `TampererPasswordOptions`
This object represents the options for password hashing and requirements when adding
a password selection or a password-protected callback selection.

**Properties**
- `hashing` (TampererPasswordOptions.Hashing) - The options for password hashing.
- `requirements` (TampererPasswordOptions.Requirements) - The requirements for the password that the user must meet when entering it.

#### `TampererPasswordOptions.Hashing`
This object represents the options for password hashing.

**Properties**
- `iterations` (integer) - The number of iterations to use for hashing the password.
- `salt_length` (integer) - The length of the salt to use for hashing the password.

#### `TampererPasswordOptions.Requirements`
This object represents the requirements for the password that the user must meet when entering it.

**Properties**
- `min_length` (integer) - The minimum length for the password.
- `max_length` (integer) - The maximum length for the password.
- `require_uppercase` (boolean) - Whether the password must contain at least one uppercase letter.
- `require_lowercase` (boolean) - Whether the password must contain at least one lowercase letter.
- `require_number` (boolean) - Whether the password must contain at least one number.
- `require_special` (boolean) - Whether the password must contain at least one special character.
- `disallowed_characters` (string) - An string of characters that are not allowed in the password. For example, if `disallowed_characters` is set to `"%"`, then the password cannot contain the `%` character.

### `TampererSelection.PasswordNoHash`
This object is a selection of type "password" that does not use hashing, and contains properties specific to this type of password selection.

Sub-object of [`TampererSelection`](#TampererSelection).

**Properties**
- password_options ([TampererPasswordOptions](#TampererPasswordOptions)) - The options for password requirements used for this selection. Hashing options are ignored for this type of selection since the password is stored in plain text.

### `TampererSelection.PasswordCallback`
This object is a selection that prompts the user for a password and calls a callback function if the entered password is correct.

Sub-object of [`TampererSelection`](#TampererSelection).

### Unmodified `TampererSelection` subtypes

#### `TampererSelection.Boolean`
#### `TampererSelection.File`
#### `TampererSelection.Color`
#### `TampererSelection.Exit`
#### `TampererSelection.Submenu`

**Properties**
- `value` ([TampererSelection.Password.Hashed](#TampererSelectionPasswordHashed)) - The hashed password object containing the hash and salt that will be used to verify the entered password.
- `password_options` ([TampererPasswordOptions](#TampererPasswordOptions)) - The options for password hashing and requirements used for this selection.
- `callback` (fun()) - The callback function that will be called when the correct password is entered.