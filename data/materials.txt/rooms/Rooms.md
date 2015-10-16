##Overview

![Rooms](./ui/toolbar/Rooms.png)

##Modding

The following modding options are available...

###[`data/`](data)[`ui.png`](ui.png)

Room icons are found in the [`ui.png`](ui.png) file.

###[`data/`](data)[`interface.spritebank`](interface.spritebank)

Named [`Sprite`] definitions are found in the [`interface.spritebank`](interface.spritebank); they are generally named `Room<roomId>` where `<roomId>` is the [`Name`](Name) of the room as defined in `materials.txt`.

It is currently not possible to use a `sprites.png` file for room icons :(

###[`data/`](data)[`materials.txt`](materials.txt)

All rooms in your prison are defined in `BEGIN Room...` definition blocks within `materials.txt`.

A list of applicable settings (and common values, where applicable) is shown below in alphabetical order. **Bold settings are mandatory**, all other settings are optional.

**`BEGIN Room`**

* **[`Name`](Name) `<roomId>`**

**`END`**

###[`data/`](data)[`scripts/`](scripts)

The object scripting API currently does not allow scripting of rooms. :(

However, objects that interact with rooms can be scripted. More information is provided in the detailed room overviews listed in the sidebar.

##Notes

...

##See Also

* [`` (Room)]( \(Room\))
