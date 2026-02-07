Settings work in part with CC's `settings` api to store custom user information.  It allows users to input their own information in an easy and comfortable style.

Each setting requires the following:
* `setting`: The data name of the setting.
  * This is what the setting is saved as, which you can later load via `settings.get(settingName)`
* `title`: The display name of the setting.
* `tp`: The type of the setting.
  * Types must be written in strings, so `"number"` is a valid type, `number` is not.
* `bigInfo`: The long string of information displayed when "hovering over" the setting.

**semi-optional:**
* `store`: If the type is `"password"`, you must specify the way the password is stored.  More info in Types Accepted.

**optional:**
* `location`: specify the location on disk of this page's settings.  Each page can be different, or the same... That's up to you.  Defaults to `.settings`.
  * You don't need `location` in each setting.  It should be at the top level of the `settings` table.


## Types Accepted
* `"string"`
  * Input any number of words, stored literally as what the user inputs.
* `"number"`
  * Input any number.  Accepts extra fields `min` and `max` to specify minimums or maximums.
* `"color"`
  * Input any color.
  * Accepts colors or colours spellings.
  * Accepts numbers (so long as they translate to a color).
* `"password"`
  * Like `"string"`, but won't display the password in the UI.
  * Requires a confirmation before editing.
  * Requires two equal entries to be set.
  * The following storage types are available (fieldname `store`):
    * `plain`: Store as plaintext.  Not secure if other people may have access to this computer.
    * `sha256`: A sha256 hash of the password.
    * `sha256salt`: Sha256 + random salt hash of a password
      * The hash is generated like so: `sha256(math.random(1, 100000) .. "," .. password)`
    * `krist`: Store as kristwallet format.
      * A kristwallet hash is generated like so: `sha256("KRISTWALLET" .. password) .. "-000"`
  * The following storage types will not be implemented:
    * Any type of encryption.
      * Encryption is not secure storage of passwords.
      * Encryption is too easy to break.
      * If you ask me to implement encryption I will respond with a quick "No."
  * Displays the way the password is stored to the user, so the user knows how their passwords are being handled.

# Example
```
settings = {
  location = ".myShopSettings",
  {
    setting = "myShop.owner",
    title = "Owner",
    tp = "string",
    bigInfo = "Who owns this shop?"
  },
  {
    setting = "myShop.name",
    title = "Name",
    tp = "string",
    bigInfo = "What is this shop's name?"
  },
  {
    setting = "myShop.itemsPerPage",
    title = "Items/Page",
    tp = "number",
    bigInfo = "How many items per page should be displayed?",
    min = 1
  },
  {
    setting = "myShop.kristAddressPassword",
    title = "Priv key",
    tp = "password",
    store = "plain",
    bigInfo = "What is your krist address' private wallet key?"
  },
  {
    setting = "myShop.backgroundColor",
    title = "BG color",
    tp = "color",
    bigInfo = "Change the main background color for the shop."
  }
}
```

![Settings Example](https://github.com/fatboychummy/Tamperer/blob/master/img/SettingsExample.png)

# Notes
* You can press the insert key to toggle input modes when typing an input.
* `location` is not required, but recommended so the data isn't saved at root level.
* Settings are best located in sub-pages!  That way you can sort your settings based on the different parts of your program they change.

[Back to Menu Creation](MenuCreation)