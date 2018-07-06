##Overview

The `Game` global is a small function library.

##Methods

The following functions might not all work in [`data/`](data)[`scripts/`](scripts)

* [`Game.DebugOut()`](Game.DebugOut\(\)) - echo a string to the [debug console](scripts#debugging)
* [`Game.Time()`](Game.Time\(\)) - get the current game time in seconds (1 game second = 1 prison minute)
* [`Game.SetChapter()`](Game.SetChapter\(\)) - Starts a new chapter. Takes one argumment: **string** Chapter
* [`Game.SetMap()`](Game.SetMap\(\)) - Loads a map by its name. Takes one argumment: **string** MapName
* [`Game.SaveMap()`](Game.SetMap\(\)) - Saves a map by its name. Takes one argumment: **string** MapName
* [`Game.AdviserIncoming()`](Game.AdviserIncoming\(\)) - Stops the script until the player answers the call. Takes a **string** argumment from a predefined list
* [`Game.AdviserSay()`](Game.AdviserSay\(\)) - Takes two argumments: **string** Adviser_Constant, **string** Sentence
* [`Game.AdviserSayBatch()`](Game.AdviserSayBatch\(\)) - Takes two **string** values (adviser, BatchDialogName ) BatchDialogName refers to sentences defined in [base-language.txt](https://github.com/aubergine10/Prison-Architect-API/wiki/language)
* [`Game.CameraMove()`](https://github.com/aubergine10/Prison-Architect-API/wiki/Game.CamMove()) - Moves the game camera. 
* [`Game.CameraZoom()`](https://github.com/aubergine10/Prison-Architect-API/wiki/Game.CamZoom()) - Zooms the game camera in or out .
* [`Game.CameraMoveAndZoom()`](Game.CameraMoveAndZoom\(\)) - Moves and zooms the game camera.
* [`Game.CamTrack()`](Game.CamTrack\(\)) - Makes the game camera track an object. Takes three argumments: **string** ObjectID, **float** Zoom, **float** time
* [`Game.CameraMoveToObject()`](Game.CameraMoveToObject\(\)) - Moves the game camera to the position of an object. Takes three argumments: **string** ObjectID, **float** x, **float** y, **float** x1, **float** y1, **float** speed, **bool** tweenMode
* [`Game.Unlock()`](Game.Unlock\(\)) - Unlocks an item for the player to use. Takes two argumments: **string** type, **string** Identifier
* [`Game.Polaroid()`](Game.Polaroid\(\)) - Spawns in a polaroid. Takes six argumments: **string** PolaroidID, **string** imagePath, **float** x, **float** y, **float** size_x, **float** size_y
* [`Game.Show()`](Game.Show\(\)) - Takes one argumment: **string** GameUiElement.
* [`Game.Hide()`](Game.Hide\(\)) - Takes one argumment: **string** GameUiElement.
* [`Game.SendEntityToRoom()`](Game.SendEntityToRoom\(\)) - Takes two argumments: **string** EntityID, **string** RoomName
* [`Game.SendEntityToPos()`](Game.SendEntityToPos\(\)) - Takes six argumments: **string** EntityID, **float** x, **float** y, **float** Orientation x, **float** Orientation y, **int** Speed
* [`Game.SendEntityToObject()`](Game.SendEntityToObject\(\)) - Takes three argumments: **string** NamedObject, **string** NamedObject, **int** Speed
* [`Game.PowerOn()`](Game.PowerOn\(\)) - Takes one argumment: **string** EntityID
* [`Game.PowerOff()`](Game.PowerOff\(\)) - Takes one argumment: **string** EntityID
* [`Game.Pause()`](Game.Pause\(\)) - Takes one argumment: **int** time
* [`Game.Sound()`](Game.Sound\(\)) - Plays a sound. Takes two argumments: **string** SoundType, **string** SoundID
* [`Game.StopSound()`](Game.StopSound\(\)) - Stops a playing sound. Takes two argumments: **string** SoundType, **string** SoundID
* [`Game.Delivery()`](Game.Delivery\(\)) - Summons a delivery truck with a quantity of a certain object. Takes three argumments: **string** DeliveryID, **int** quantity, **string** ObjectID
* [`Game.Spawn()`](Game.Spawn\(\)) - Creates an entity. Takes three argumments: **string** ObjectID, **string** EntityID, **float** x, **float** y
* [`Game.GiveEquipment()`](Game.GiveEquipment\(\)) - Equips the target entity with a piece of equipment as defined in objects. Takes two argumments: **string** EntityID, **string** EquipmentID
* [`Game.DropEquipment()`](Game.DropEquipment\(\)) - Forces the target entity to drop the currently equipped item. Takes one argumment: **string** EntityID
* [`Game.GameOver()`](Game.GameOver\(\)) - Ends the current scenario.

##See Also

* [`data/`](data)[`scripts/`](scripts):
  * [Script Debugger](scripts#debugging)
  * [`Update()`](Update\(\))