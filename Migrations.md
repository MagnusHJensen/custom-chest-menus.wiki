This is only a list of breaking changes, for new features check changelogs and other wiki pages.


# Migrating from v1 to v2

Breaking changes: 
- `nbt` is removed from the top-level item object, and will now have to be set under `components -> "minecraft:custom_data"`
- `lore` is removed from the top-level item object, and will now have to be set under `components -> "minecraft:lore"` which takes a list of component JSON's in a string.
- Crafting item counts `quantity` is now renamed to `count`
- Removed single `command` key from Command action, use `commands` array key instead.
