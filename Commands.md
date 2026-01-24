Here you can find a list over all available commands, that can be used in the mod.

## User commands
The following commands can be run by any user on the server

| Command | Arguments (Is required?, Type of argument) | Description |
|---------|-----------|-------------|
| `/ccm open <menuId>`  | - `menuId` (Required, String) The ID of the menu you want to open<br> | Opens the specified Custom Chest Menu |

---

## Server admin commands
The following commands listed can be run by any server admin. (OP's)

_Note: This mod does not have any integration with permission mods yet. If this is a feature you want to see, add a comment on [this feature request](https://github.com/MagnusHJensen/custom-chest-menus/issues/13)_

| Command | Arguments (Is required?, Type of argument) | Description |
|---------|-----------|-------------|
| `/ccm open <menuId> [player]`  | - `menuId` (Required, String) The ID of the menu you want to open<br> - `player` (Optional, player name or uuid) The player you want to open the menu for | Opens the specified Custom Chest Menu |
| `/ccm reload`  | None | Reloads all menu JSON's, works without server restart |
| `/ccm bind <menuId>`  | - `menuId` (Required, String) The ID of the menu you want to start binding to blocks or entities<br> | Starts binding mode for the given menu, right-clicking any block or entity will bind the menu to them. If interacted with outside of bind mode, the menu bound will open |
| `/ccm unbind`  | None | Start unbinding mode, right-clicking any bound block or entity will unbind it |
| `/ccm stop-binding`  | None | Stops any binding or unbinding mode |
| `/ccm list-bindings`  | None | Will list all bindings in the current world with click actions to teleport to block pos or an entity's last seen position |
| `/ccm bind-overlay`  | None | Will toggle the bind-overlay which highlights blocks and entities with a border around them, to see which is bound and which is not |



<br>

---

**Page Change log**

| Version/Date | Change | 
|-------|-------|
| 1.4.0 | Added this page |