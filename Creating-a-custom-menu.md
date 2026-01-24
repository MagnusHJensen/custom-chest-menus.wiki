To create a custom menu for **Custom Chest Menus**, you need to write a JSON file that adheres to the [current specification](https://github.com/MagnusHJensen/custom-chest-menus/blob/1.21.1/docs/v1.schema.json).

_If you aren't good with how to write JSON, you can use [this website](https://json.magnusjensen.dk/?schemaUrl=https%3A%2F%2Fraw.githubusercontent.com%2FMagnusHJensen%2Fcustom-chest-menus%2Frefs%2Fheads%2F1.21.1%2Fdocs%2Fv2.schema.json&utm_source=github&utm_medium=ccm-wiki) to help build out a menu._

## Starter example
To quick start your journey with **Custom Chest Menus**, there is an [starter example](https://github.com/MagnusHJensen/custom-chest-menus/blob/1.21.1/docs/starter_example.json) provided you can look at for inspiration or download and start building out from there.

## Adding a custom menu
Now that you have a JSON file that adheres to the specification, we can add it to the game.

All your custom menus, should live under the following folder:
### For Servers
`Server Folder/<World Name>/serverconfig/customchestmenus/<JSON file>`
  - `Server Folder` => Is the top level folder your server has
  - `World Name` => the name of the world you want to add the menus to
  - `JSON File` is your custom menu `.json` file.

### For singleplayer
`Minecraft Instance/saves/<World Name>/serverconfig/customchestmenus/<JSON file>`
  - `Minecraft Instance` => Is the minecraft folder, this can often be opened directly from your minecraft launcher.
  - `World Name` => the name of the world you want to add the menus to
  - `JSON File` is your custom menu `.json` file.