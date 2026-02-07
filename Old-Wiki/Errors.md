## `Page: name is of wrong type. (expected string, got x)`

### cause:
The page's name is missing (or you somehow put something stupid in instead of a name).

### fix:
```
{
  name = "my page's name",
  ...
}
```

## `Page <page_name>: platform is of wrong type. (expected string, got x)`

### cause:
The page's platform is missing (or you somehow put something stupid in instead of a platform type).

### fix:
```
{
  ...
  platform = "turtle", -- "computer" and "pocket" also work.
  ...
}
```

## `Page <page_name>: info is of wrong type. (expected string, got x)`

### cause:
The page's info field is missing (or you somehow put something stupid in instead of a string of information).

### fix:
```
{
  ...
  info = "Information about this page",
  ...
}
```

## `Page <page_name>: bigInfo is of wrong type. (expected string, got x)`

### cause:
The page's big information is missing (or you somehow put something stupid in instead of a string of information).

### fix:
If this is the root-level page, bigInfo can be left as an empty string.  In a future version of Tamperer, bigInfo will not be required in the root level page (as it is unused)
```
{
  ...
  bigInfo = "",
  ...
}
```

## `Page <page_name>: colors is of wrong type. (expected table, got nil)`

### cause:
The page's table of colors is missing (or you named the table `colours`).

### fix:
Currently, Tamperer expects a table of colors, and it expects it to be named `colors`.  The colors themselves can be either spelling, but the table itself must be `colors`.  This will be resolved in a future version of Tamperer.

```
{
  colors = {
    ...
  },
}
```

## `Page <page_name>: colors.[bg/fg] is of wrong type. expected table, got x)`

### cause:
The colors table expects two tables inside of it, the background (`bg`) and foreground (or text, `fg`) color tables.  You are missing one of these tables.

### fix:
```
{
  colors = {
    bg = {
      ...
    },
    fg = {
      ...
    },
  },
}
```

## `Page <page_name>: colors.[bg/fg].[something] is of wrong type. (expected string, got x)`
### cause:
You are missing some color parameters.

### fix:
Check the [colors](Colors) page for information.

## `Menu is designed for a different platform (<platform>)`

### cause:
Either this menu is not designed for the platform you are running it on, or you entered the wrong name of platform.

### fix:
If the platform is `turtle`, make sure you run it on a turtle.

If the platform is `computer`, make sure you run it on a computer

If the platform is `pocket`, make sure you run it on a pocket computer.

If the platform set is not one listed above, then the author of the menu made a mistake.

## `Page <page_name>, setting <index>: title is of wrong type. (expected string, got x)`

### cause:
The setting at index `index` has a title which is of the wrong type (or missing).

### fix:
Create a string title.

## `Page <page_name>, setting <index>: bigInfo is of wrong type. (expected string, got nil)`

### cause:
The setting at index `index` has a bigInfo which is of wrong type (or missing).

### fix:
Create a string bigInfo.

## `Page <page_name>, setting <index>: setting is of wrong type. (expected string, got nil)`

### cause:
Do I have to repeat myself this many times?

### fix:
Create a setting, note: this setting is what is saved, which you can later retrieve via `settings.get(setting)`

## `Page <page_name>, setting <index>: setting is of wrong type. (expected string, got nil)`

### cause:
bruh I'm not saying it again.

### fix:
tp is the type of setting this is, available options currently are `"string"`, `"number"`, `"color"`, `"boolean"`, and `"password"`.

# Non-crashing errors:


## `Unsupported type`

### cause:
You've set a setting's `tp` to a bad value.

### fix:
Available types are:
- `"string"`
- `"number"`
- `"color"`
- `"boolean"`
- `"password"`

# More coming soon...