# Lua reference

Scripts in Peach are Lua. This is the set of names a script can use while the game is playing, both in the editor and in an exported game.

A script error is written to the game console. The game keeps running.

## Where the code lives

A menu or a component can point at a script asset, and it can also keep its own script. The asset runs first. The menu or component script runs second, so a function with the same name replaces the one from the asset. Either one can be used on its own.

Check Global on a script to run it when play starts, before the entry menu. In the editor, that is when Start or Restart begins the session. Its functions are available to every script. `local function` stays in that file. Properties lists the global scripts under Load order. Drag them to choose the order. A later script replaces a function of the same name. A menu, scene, composite, or component that defines the same name uses its own while that script runs. The global function stays in place for the other scripts. A page script or a mixin still calls the global function. An `onLoad` in a global script does not run as every object's `onLoad`.

Hooks have to be global functions. This runs:

```lua
function onLoad()
end
```

This does not, because the name stays local to the file:

```lua
local function onLoad()
end
```

## Properties

A component script, or a composite script, can declare properties at the top, before any other code. Each property is one line:

```lua
---@property targetPage bookPage "Next Page"
```

`targetPage` is the name the script reads. `bookPage` is the type. `"Next Page"` is the label shown in the properties sidebar. Blank lines and other comments can sit above these lines. A line of code ends the list, so a property line written below a function is ignored.

The type is one of `string`, `text`, `integer`, `float`, `boolean`, `bookPage`, `menu`, `button`, `image`, `audio`, `script`, `panel`, `collection`, `book`, `composite`, `scene`, `tileset`, or `sprite`. `string` and `text` are the same, and the value starts as `""`. An `integer` is a whole number and starts at `0`. A fractional value is cut toward zero, so `3.9` becomes `3`. A `float` is a number and starts at `0`. A boolean starts as `false`. An asset type is that asset's path, such as `"characters/Hero"`, or `""` when nothing is chosen. A `bookPage` is a table with `book` and `page` when both are chosen, and `""` otherwise. That table can be passed to `viewer:load`.

The value is stored on the placed copy. Two copies of one composite can hold different values. Select the composite's slot, in the menu or composite that contains it, to edit the properties declared by the composite's script. Select a piece inside the composite editor to edit the properties declared by that piece's script. A menu script does not declare properties.

A script asset and a local script can both declare properties. The same name uses the line from the local script. The script editor suggests these names, and suggests `book` and `page` after a `bookPage` name. A piece inside a composite is also offered the composite script's property names. The name is ready when the script runs. Each time the script is prepared, the name is set back to the saved value. Assigning `targetPage` while the game is playing does not change the property in the editor. `local targetPage` hides the property. A piece inside a composite can see the composite script's property names, the same way it can see that script's functions.

## When a script runs

`onLoad` runs when `game.openMenu` opens a menu, including the entry menu when play starts, and when `game.openModal` opens a menu over the current one. The menu is filled from its saved values first, then `onLoad` runs. During `onLoad`, `self` is that menu. `parent` is nil.

Every component has `onLoad`. A button, a label, a collider, a Z field, and the rest can change themselves when the visit opens. `self` is that component. `parent` is the menu, scene, composite copy, or frame it sits in. A piece in a Z field has the canvas, not the field. `parent.parent` continues outward. A menu script and a scene script have no parent. `parent` and `self` are available for the whole script, including `onInteract` and the other events. `parent` and `new` cannot be a script id or a property name.

The pieces inside a canvas run `onLoad` first, then that canvas. A button inside a composite runs, then the composite, then the menu. A component on a scene runs before the scene. A persistent scene runs those `onLoad` functions once. Back and Forward do not run them again. A component added with `new` runs `onLoad` before the call returns.

```lua
function onLoad()
  self.enabled = parent.unlocked
end
```

A composite has `onLoad`, `onShow`, and `onUpdate` on its asset, from its script asset and then its local script. The slot placed on a menu does not have its own copies of those functions. Each copy runs its own `onLoad` after the pieces inside it have run theirs, and before the menu's `onLoad`. `onShow` runs after that `onLoad`, still before the menu's `onLoad`. The innermost composite runs first, then the composite that contains it. A hidden copy on a menu still runs both. A composite inside a scene runs `onShow` when that scene is shown, including on a later menu when the scene is persistent and its `onLoad` does not run again. Back and Forward do not run them again. During a composite's `onLoad`, `onShow`, and `onUpdate`, `self` is that copy. `self.bar` is the child whose script id is `bar`. From the menu, that same child is `game.currentMenu.foo.bar` when the slot's script id is `foo`. A composite child keeps going, so `game.currentMenu.foo.bar.baz` is the piece inside `bar`. A child script id wins over a property of the same name. A disabled composite leaves its pieces unclickable.

`originX` and `originY` are a point on the composite's own canvas, in its pixels. A placed copy's `x` and `y` are where that point sits on the parent. `0, 0` is the top-left, so existing composites stay where they were. A hidden composite still runs `onUpdate`. `onUpdate(dt)` runs once for each copy while its menu is on screen, after the pieces inside it and before the menu's `onUpdate`. `dt` is the seconds since the previous frame, and a long pause counts as a tenth of a second. A modal pauses those copies with the menu. A composite inside a scene runs while that scene is on screen, before the scene's `onUpdate`. An error is written once, as `Composite Name onUpdate: ...`, and that copy's `onUpdate` stops until the menu opens again.

Back and Forward return a menu as the player left it. They do not run `onLoad` or `onShow`.

`onInteract` runs when the player clicks a button, an image, or a sprite, if that component defines the function. During `onInteract`, `self` is the component that was clicked. A button or sprite with `enabled` set to `false` does not run it. A hidden component does not run it. A component with no `onInteract` does nothing.

`onChange` runs when the player edits an input: a text field, text area, toggle, toggle group, slider, dropdown, or a text field or dropdown on a page. It does not run when a script sets the value. During `onChange`, `self` is the component the player edited.

A sprite also has `onFrame`, `onFrameEvent`, `onLoop`, and `onFinish`, which follow its animation as it plays. During them, `self` is that sprite. See [Playback events](#playback-events).

A change made by a script lasts for that visit to the menu. Leaving with `game.openMenu` and coming back starts a fresh visit. Back and Forward restore the visit, including those changes. An edit in the inspector writes the saved value and clears the visit's change for that one property.

`game.state` is the place for values that should last across menus. It stays for the whole play session. In the editor, Start begins that session from the entry menu, and Stop ends it. Restart starts a new session from the entry menu. That session has an empty `game.state`, and the entry menu's `onLoad` runs again. An exported game starts when it opens.

## Paths

A path is text, counted from the project folder. It does not include the file suffix.

`rooms/Main Menu.menu.json` is the path `"rooms/Main Menu"`.

`Collections/Items.collection.json` is `"Collections/Items"`.

`Books/Journal.book.json` is `"Books/Journal"`.

`ui/Badge.composite.json` is `"ui/Badge"`.

`Sprites/Walker.sprite.json` is `"Sprites/Walker"`.

The same kind of path is used for images, buttons, panels, books, audio, and sprites. A path that does not match an asset of the right kind is an error, and the current value stays as it was.

Setting a path property to `nil` shows the saved asset again.

## Names in every script

| Name | What it is |
| --- | --- |
| `game` | The game. Menus, modals, saved data, and collections are reached from here. |
| `self` | The menu during its `onLoad` and `onUpdate`. The scene during its `onLoad`, `onShow`, and `onUpdate`. The composite copy during its `onLoad`, `onShow`, and `onUpdate`. The component during `onInteract` and `onChange`. The sprite during its playback events. The page viewer inside a page's `visible` and `value` scripts. |
| `print(...)` | Writes to the game console. |

`print` prints strings. Anything else is printed as `?`. To see a boolean, write it into a label, or test it with `if`.

## game

```lua
game.currentMenu
game.currentModal
game.state
game.openMenu("rooms/Town")
game.openModal("rooms/Confirm")
game.closeModal(game.currentModal)
game.loadCollection("Collections/Items")
game.registerKey(BTN_SPACE, "down", onJump)
game.saveSlot(1, "characters/Hero")
game.loadSlot(1)
game.slotInfo(1)
game.customSaveSlot(1, data, info)
game.customLoadSlot(1)
game.customSlotInfo(1)
game.importSaves()
game.exportSaves()
game.importCustomSaves()
game.exportCustomSaves()
game.audio("theme")
game.playSound("ui/Click")
game.volume
game.stopAudio()
game.pauseAudio()
game.resumeAudio()
```

`game.currentMenu` is the menu in back. A modal does not replace it. A component with a script id is a field of the menu:

```lua
game.currentMenu.play.text = "Move Forward"
```

The script id is the name you typed for that component. It has to be a Lua name. Two components on the same menu, or on the same composite, cannot share one. `new` is reserved.

A script can add a component to a menu, a modal, a scene, or one composite copy for this visit. `new` is a table of constructors, so the canvas's own list stays short:

```lua
local player = game.currentMenu.new.composite("Composites/Player", "player")
player.x = 50
player.y = 50
```

`composite`, `image`, `button`, `panel`, `scene`, and `sprite` take an asset path. `scene` adds a scene viewer. `label` and `text` take the text. `collider` takes `"square"` or `"circle"`. The script id is optional. Leave it out and the name comes from the asset, with `player2` when `player` is taken. The component starts at `0, 0`, on top of that canvas, at the asset's own size. A composite runs its pieces' `onLoad`, then its own `onLoad` and `onShow`, before the call returns, innermost first. Any other component runs `onLoad` before the call returns. Its `onUpdate` starts on the next frame. A scene that is not showing yet waits to run `onShow`.

The same `new` table is on a scene, on a composite copy, on a Z field that has a script id, and on a frame. A frame's `new` adds the component inside that frame. The canvas `new` does not add a frame. A scene viewer adds to the shared scene, so every viewer of that scene shows the new piece. Adding through the field puts the component inside that field. It starts at `z` 0 and sorts with the pieces already there. The canvas still finds it by its script id. `player:remove()` takes off a component a script added. The saved menu, scene, and composite stay as they were. Restart drops what a menu added. A persistent scene keeps those pieces in the save.

A composite is reached by the script id of its slot. Its children are fields of that slot:

```lua
game.currentMenu.foo.bar.text = "Ready"
self.bar.enabled = false
```

`self.bar` is available inside the composite's `onLoad`, where `self` is that copy. `game.currentMenu.foo.bar` is the same child from the menu when the slot is `foo`. If `bar` is also a composite, `game.currentMenu.foo.bar.baz` continues. Two copies of one composite keep separate values. A child named `enabled` or `visible` is that child, and the composite's own field is still `self.enabled` or `self.visible` when no child uses that name.

A function written on a menu or a scene belongs to that canvas. The caller uses a colon, and inside the function `self` is that canvas. A child name wins over a function of the same name. `collisionAt` wins over a function named `collisionAt`.

```lua
function paint()
  self.play.text = "Ready"
end
```

```lua
game.currentMenu:paint()
```

A function written on the composite belongs to that copy. The menu calls it through the slot, and inside the function `self` is the copy:

```lua
function paint()
  self.bar.text = "Ready"
end
```

```lua
game.currentMenu.foo.paint()
```

A script on a piece inside the composite can call `paint()` as a global. A child script id wins over a function of the same name.

A function written on a button, a label, or any other component belongs to that component. The caller uses a dot. Inside the function, `self` is the component and `parent` is the canvas it sits on. `local function` stays private. A field such as `text` or `click` wins over a function of the same name. A function on the menu does not appear on the component.

```lua
local function hidden()
end

function greet(name)
  self.text = name
end
```

```lua
self.mark.greet("Hi")
```

A name assigned without `local` belongs to that object. Another script can read it and change it. `skillSelected = "Wait"` on a menu is `game.currentMenu.skillSelected`. `note = "wait"` on a button is `game.currentMenu.play.note`. A composite's name is on that copy, such as `game.currentMenu.badge.picked`. A scene's name is on the scene. A piece there reaches it through `parent`, such as `parent.picked = "Guard"`. A frame keeps a name the same way. A `local` stays in the script that wrote it. A child name, such as `play`, and a built-in field, such as `text`, stay as they are.

`game.state` starts as an empty table. A script can create tables there and keep them for the rest of the session:

```lua
game.state.gamedata = game.state.gamedata or {}
game.state.gamedata.gold = 12
```

`game.saveSlot(index, image)` stores the play session in that slot. The index starts at 1. There is no fixed number of slots. The save includes `game.state`, the current menu, and the menus behind it on Back. It also includes every persistent scene that has already been shown: the component changes and the script values, including locals those functions close over. It leaves out menus still waiting on Forward, and it leaves out any open modal. After a load, Forward does nothing. The image is optional. It is an image asset path, such as `"characters/Hero"`, and it is the slot's icon.

`game.loadSlot(index)` brings that session back and closes any modal. The current menu runs `onLoad` again, so it can register its keys. Menus further back keep the component changes from the save, and their `onLoad` does not run, so their keys are not registered again. A persistent scene comes back with the values it had, and its `onLoad` does not run again. `onShow` runs when a viewer shows that scene after the load. A scene that is not persistent starts over with the menu that shows it. An empty slot is an error and the game stays as it is.

`game.slotInfo(index)` returns a table with `image` and `time`, or `nil` when the slot is empty. `image` is the path passed to `saveSlot`, or `nil` when none was stored. `time` is the moment the slot was saved, in the computer's local time, as text such as `"2026-10-25T08:00:00"`. The hour follows the timezone of the computer reading the slot.

```lua
function onInteract()
  game.saveSlot(1, "characters/Hero")
end
```

```lua
local info = game.slotInfo(1)
if info then
  game.loadSlot(1)
end
```

`game.customSaveSlot(index, values, details)` stores two tables the script chooses. The slots are separate from `saveSlot`. `game.customLoadSlot(index)` returns the values table, and the script decides what to do with it. `game.customSlotInfo(index)` returns the details table, or `nil` when that slot is empty. An empty `customLoadSlot` is an error and changes nothing.

```lua
game.customSaveSlot(1, { gold = game.state.gold }, { label = "Morning" })
local data = game.customLoadSlot(1)
local info = game.customSlotInfo(1)
```

`game.importSaves()` and `game.exportSaves()` read and write a file that holds every `saveSlot` slot. `game.importCustomSaves()` and `game.exportCustomSaves()` do the same for custom slots. Each call opens a file picker and returns immediately. Export writes the file the player chooses. Import replaces every slot of that kind when the player chooses a file. Cancel leaves the slots as they are. A file from the other kind of save is an error and does not replace anything.

A save keeps `nil`, booleans, numbers, strings, and tables. A list has to use indexes 1, 2, 3, and so on with nothing skipped. A function is left out. A menu, a component, and a collection entry are left out. A table that refers to itself is an error, and that slot is not written.

A collection is stored as its path plus the changes from `:save()`. Loading the slot loads that collection again and applies the changes. A book is stored by its path and loaded again as a new snapshot. A page is stored by its book and its chapter/page path. A collection, book, and page each have a read-only `type` and `path`. `type` is `"collection"`, `"book"`, or `"page"`. `path` is the asset path, and a page's path is the chapter and page, such as `"Chapter/Page"`.

`game.openMenu(path)` opens that menu and runs its `onLoad`. Opening the menu that is already open starts that visit over: the changes from the visit are cleared, and `onLoad` runs again. A missing menu is an error and the current menu stays. Opening a menu also closes any modal.

`game.openModal(path)` opens any menu over the current one and runs that menu's `onLoad`. The menu behind stays put and does not run `onLoad` again. A modal can open another modal. `game.currentModal` is the one on top, or `nil` when no modal is open. Opening the modal that is already on top starts that visit over and runs `onLoad` again. A missing menu is an error and the screen stays as it is.

`game.closeModal(game.currentModal)` closes the top modal. If you kept an earlier modal in a variable, `game.closeModal` on that one also closes every modal above it. The menu that remains does not run `onLoad`. Clicks on the dimmed area around a modal do nothing. Opening or closing a modal does not add a Back or Forward step. Leaving the menu, with `game.openMenu`, Back, or Forward, drops its modals, and coming back does not open them again.

```lua
function onInteract()
  game.openModal("rooms/Confirm")
end
```

```lua
function onInteract()
  game.closeModal(game.currentModal)
end
```

During a modal's `onLoad`, `self` and `game.currentModal` are that modal. Its components are `game.currentModal.ok`, not `game.currentMenu.ok`. The menu behind is still `game.currentMenu`.

`game.registerKey(keycode, event, function)` listens for one key while this menu is the one on screen. `event` is `"down"` or `"up"`. Down runs once when the key is pressed. Holding the key does not run it again. Up runs when the key is released. The function is called with no arguments.

`BTN_A`, `BTN_SPACE`, `BTN_LEFT`, and the rest are the physical keys. `BTN_A` is the A key even when Shift is held. Each name's value is that key's code, such as `"KeyA"` or `"Space"`. `registerKey` accepts the name or the code string.

A new menu starts with no keys. Opening the same menu again clears them, and `onLoad` registers them again. Back and Forward bring back the keys from that visit. They do not run `onLoad`. A scene or composite registers its keys in `onShow`, which runs on each new visit that shows it. A modal has its own keys. While it is open, only those keys run. The menu behind keeps its keys, and they run again when the modal closes. The scene's `onShow` runs on that modal only when the modal is showing the scene.

Keys do nothing while a text field, text area, dropdown, or other input is focused. Registering the same key and event again replaces the function. `nil` removes that one binding.

`game.keyDown(BTN_A)` is `true` while that key is held down, and `false` otherwise. It is also `false` while a text field or other input is focused. Holding a key does not run `registerKey` again.

```lua
function onLoad()
  game.registerKey(BTN_SPACE, "down", function()
    game.currentMenu.play.text = "Go"
  end)
end
```

## Audio

There is one audio asset. A script plays it in two ways.

`game.audio(name)` returns a reusable player. The same name always returns that player. `sound` is an audio path, or `nil` to clear it. `loop` is true or false. `volume` is 0 to 1. `time` is the position in seconds. `duration` is the length in seconds. `playing` is true while it is playing. `paused` is true while it is paused. `:play()` starts from the beginning. `:pause()` holds the position. `:resume()` continues. `:stop()` stops and returns to the start. `:fade(volume, seconds)` moves the volume over that time. A fade to 0 stops the player when it arrives. Changing `sound` while the player is going starts the new file. Music keeps going when the menu changes, until a script stops it. A global script can create a player and set its sound when play starts, before the entry menu.

```lua
local theme = game.audio("theme")
theme.sound = "music/Theme"
theme.loop = true
theme.volume = 0.8
theme:play()
theme:fade(0, 1.5)
```

`game.playSound(path)` plays that audio once. `game.playSound(path, volume)` sets the volume for that play. A one-shot cannot loop, and it goes away when it finishes.

`game.volume` is the game volume, from 0 to 1. `game.stopAudio()` stops every player and one-shot. Stop, Restart, and loading a save also stop audio, and a load then puts back the reusable players from that slot. One-shots are not saved.

`game.pauseAudio()` pauses the reusable players and one-shots that are playing at that moment. A player that was already paused stays paused. A second `pauseAudio` while that hold is on does nothing. `game.resumeAudio()` continues only the plays that `pauseAudio` held. `resumeAudio` with no matching pause does nothing. A play that ends during the hold is dropped. A fade keeps its place. `stopAudio`, Restart, and loading a save clear the hold. A play started during the hold starts immediately, so a pause menu can still click. `resumeAudio` leaves those new plays as they are. In the editor, Pause and leaving the Game tab use that same hold, and Resume continues only the plays that were going. A track a script had already paused stays paused.

The first click or key in the game unlocks audio in the browser.

`onUpdate(dt)` runs on every frame while that menu is the one on screen. `dt` is the number of seconds since the previous frame. A long pause counts as a tenth of a second, so one stalled frame cannot throw the menu across the screen. During `onUpdate`, `self` is the menu. Composites on that menu run their own `onUpdate` first. A modal pauses the menu behind it, and only the modal's `onUpdate` runs. Back and Forward keep the same `onUpdate`. They do not run `onLoad`. An error is written once, and that menu's `onUpdate` stops until the menu opens again.

```lua
function onUpdate(dt)
  if game.keyDown(BTN_RIGHT) then
    self.hero.x = self.hero.x + 80 * dt
  end
end
```

## Scenes

A scene is a canvas of components with `onLoad` and `onUpdate`, like a menu. It is shown through a Scene Viewer on a menu. `viewX` and `viewY` are the top-left of that window, in scene pixels. `scale` is a whole number, 1 or more. At scale 2, each scene pixel is a 2 by 2 block. `width` and `height` are the viewer widget, in the menu's pixels, and a script can change them. `viewWidth` and `viewHeight` are how many scene pixels that window shows right now. They follow the scale: a viewer that is 200 by 100 in the editor, at scale 2, reports a viewWidth of 100 and a viewHeight of 50. They cannot be set.

Scale with the viewer keeps that crop when the viewer gets larger on screen, and the pixels grow with it, so `viewWidth` and `viewHeight` stay put. With scale with the viewer off, `scale` stays the pixel size and a larger viewer shows more of the scene, so `viewWidth` and `viewHeight` grow and shrink with the viewer. Past the edges of the scene, the menu shows through.

Two Scene Viewers pointed at the same scene share one copy for that visit. `onLoad` runs once when the menu opens, before the menu's `onLoad`. `onShow` runs after that, once a viewer of the scene is visible. Composites inside the scene run `onShow` first, from the inside out, and then the scene does. `onUpdate(dt)` runs once while that menu is on screen and at least one of those viewers is visible. `self` is the scene, so the scene moves `self.hero`. The menu reaches the same hero through the viewer, as `game.currentMenu.camera.hero`. Each viewer keeps its own `viewX`, `viewY`, and `scale`. Setting `scene` to a scene path shows that scene. `nil` restores the scene chosen in the editor.

Mark the scene Persistent to keep that copy when the menu changes. `onLoad` runs the first time a viewer shows it, and a later menu does not run it again. `onShow` runs on that later menu, after the saved state is back, so `game.registerKey` belongs in `onShow` and one-time setup belongs in `onLoad`. Script locals stay, and so do the component changes the script made, such as `self.hero.x`. Back and Forward show that same state, and they do not run `onShow` again. Hiding the viewer and showing it on the same menu does not run `onShow` again either. `onUpdate` still runs only while a viewer of that scene is visible, so a menu that does not show it leaves the state sitting there. If every viewer is hidden when the menu opens, `onShow` waits until one is visible. `game.saveSlot` stores that copy, and `game.loadSlot` puts it back. `onLoad` does not run again. `onShow` runs when a viewer shows the scene after the load. The same rules as `game.state` apply to those script values: a function is left out, and a component reference is left out. If the scene's script or its components changed in the editor after the save, that scene starts over instead. Restarting the game starts the scene over, so `onLoad` and `onShow` both run again. A scene that is not persistent starts over on each menu, and both run again. It is not stored with the save.

A click inside the viewer lands on the scene component under that pixel. Hiding a viewer hides its window. When every viewer of a scene is hidden, that scene's `onUpdate` does not run. A modal pauses the scene with the menu behind it. An error is written once, as `Scene Name onUpdate: ...`. That `onUpdate` stops until the menu opens again, or, for a persistent scene, until the game restarts. Keys registered from the scene stay with that menu visit. Once `onShow` has run, those keys keep firing for the rest of the visit, including while the viewer is hidden. They are not brought along to the next menu. The next menu's `onShow` registers them there.

```lua
function onLoad()
  self.hero.x = 40
end

function onShow()
  game.registerKey(BTN_RIGHT, "down", function()
    self.hero.x = self.hero.x + 16
  end)
end

function onUpdate(dt)
  local view = game.currentMenu.camera
  view.viewX = self.hero.x - view.viewWidth / 2
  view.viewY = self.hero.y - view.viewHeight / 2
end
```

## Tiles

A tile shows one cell of a tileset. In the editor, Choose tile opens the sheet. Click a cell, then use it. `tile:setTile("tiles/Dungeon", 0, 0)` chooses that tileset and that cell. `0, 0` is the top-left cell of the image. `tile.tileset`, `tile.tileX`, and `tile.tileY` read the current choice. A merged picture hangs off the chosen cell: that cell sits on the component, and the rest of the merge extends past it. The component's width and height are one cell until it is resized, and resizing stretches the picture.

A tilemap is a grid. Each cell remembers its own tileset, so one map can mix ground from one sheet and trees from another. `local path, column, row = tilemap:getTile(x, y)` reads a cell. `path` is that cell's tileset, such as `"tiles/Dungeon"`. An empty cell, or a cell outside the map, returns nil. `tilemap:setTile(x, y, "tiles/Dungeon", column, row)` paints that cell for this visit. The saved map stays as it was. A cell outside the map, a tile outside the image, or a missing tileset is an error.

The map's cell width and cell height are its grid. A tile from any tileset is drawn into one of those cells, so a larger or smaller tileset is scaled to the grid. The chosen cell lands on the map cell. A merged picture hangs off it and can cover the cells around it. Cells are drawn from the top row downward, left to right, so a lower cell paints over a picture hanging down from above. That is how a tree from one tileset layers over grass from another.

```lua
function onUpdate(dt)
  local path, column, row = self.ground:getTile(2, 1)
  if path ~= nil then self.ground:setTile(2, 1, path, column + 1, row) end
end
```

## Sprites

A sprite is a set of named animations. Each animation has its own frames, canvas size, origin, speed, and loop setting. A sprite component on a menu, a scene, a composite, or a frame plays one of them. Components that share a sprite each keep their own animation and frame. The editor chooses the sprite, the starting animation, Play on open, and the two flips. With Play on open off, the first frame holds until a script plays it.

`x` and `y` are where the animation's origin sits. `width` and `height` size the starting animation, and the other animations draw at that same scale, so reading them returns the same size whichever animation is showing. Switching animations keeps the origin still. A negative `width` or `height` mirrors the picture around the origin. Pixels stay sharp when scaled. The whole canvas of the current animation takes clicks and the pointer, including its transparent pixels. Inside a frame, the starting animation fills the sprite's slot, and `x` and `y` read the top left of that slot.

| Field or call | What it does |
| --- | --- |
| `sprite` | A sprite path, such as `"Sprites/Walker"`. A different sprite starts its default animation from frame 1 and plays. `width` and `height` then size that default animation. |
| `animation` | The name of the current animation. A different name starts from frame 1 and plays. The current name leaves playback as it is, so `onUpdate` can set it on every frame. An unknown name is an error, and the current animation carries on. |
| `frame` | The position in the animation. 1 is the first frame. It takes a whole number up to the number of frames. Setting it leaves a playing sprite playing and a held sprite held. |
| `playing` | `true` while frames are advancing. It cannot be set. |
| `finished` | `true` after an animation with loop off reaches its end. The final frame holds. It cannot be set. |
| `flipX`, `flipY` | `true` mirrors the picture around the origin. |
| `enabled` | `false` ignores clicks. The animation keeps playing. |
| `onInteract` | Runs when the player clicks the sprite. |
| `onFrame`, `onFrameEvent`, `onLoop`, `onFinish` | Run as the animation plays. See [Playback events](#playback-events). |
| `sprite:start()` | Plays the current animation from frame 1. |
| `sprite:stop()` | Holds the current frame. |
| `sprite:resume()` | Continues from the held frame. A finished animation stays finished. |
| `sprite:click()` | Runs `onInteract`. |

A sprite also has the fields every component has, such as `x`, `visible`, and `color`.

A finished animation plays again with `start()`. Setting `animation` to the name it already has leaves it finished. Setting `frame` on a finished animation clears `finished` and holds that frame until `resume()`.

`nil` restores the editor's choice for `sprite`, `animation`, `flipX`, or `flipY`. A restored `sprite` or `animation` starts from its first frame and plays. `sprite` and `animation` read `nil` when no sprite is chosen. `frame` reads `nil` when there is no frame to show.

```lua
function onUpdate(dt)
  local hero = self.hero
  if game.keyDown(BTN_RIGHT) then
    hero.animation = "walk"
    hero.flipX = false
    hero.x = hero.x + 60 * dt
  else
    hero.animation = "idle"
  end
end
```

`new.sprite` adds a sprite for this visit. It takes the canvas size of the sprite's default animation, puts its origin at `0, 0`, and plays.

```lua
local walker = game.currentMenu.new.sprite("Sprites/Walker", "walker")
walker.x = 100
walker.y = 200
walker.animation = "walk"
```

A script property can ask for a sprite. Its value is the sprite's path, or `""` when nothing is chosen.

```lua
---@property look sprite "Look"

function onLoad()
  if look ~= "" then
    self.sprite = look
  end
end
```

Sprites advance on the game tick, and their playback events run then, before `onUpdate`. Pause and leaving the Game tab hold them. Restart starts them over. A modal holds the sprites on the menu behind it. Back and Forward return the frame you left. A persistent scene keeps each sprite's animation and frame across menus. A hidden sprite keeps advancing. A scene with every viewer hidden holds its sprites.

`game.saveSlot` stores each sprite's animation, frame, playing state, and flip, along with a sprite a script chose. `game.loadSlot` runs `onLoad` on the current menu again, so a `start()` there begins the animation over. A sprite added with `new` on a menu is left out of the save, like other added components. A persistent scene keeps the sprites added to it.

### Playback events

A sprite's script can define functions that follow its animation.

| Function | When it runs |
| --- | --- |
| `onFrame(frame, animation)` | For each frame playback reaches. `frame` counts from 1. It also reports the first frame shown when an animation starts playing: when the menu opens with Play on open, after `start()`, after a new `animation` or `sprite`, and when a held sprite plays for the first time. |
| `onFrameEvent(event)` | When playback reaches a frame that has an event, right after `onFrame` for that frame. `event` is the name given to the frame in the sprite editor. |
| `onLoop(animation)` | When a looping animation wraps to the start, before `onFrame` for frame 1. |
| `onFinish(animation)` | When an animation with loop off ends, after the last frame has had its time. |

```lua
function onFrameEvent(event)
  if event == "step" then
    game.playSound("sounds/Step")
  end
end

function onFinish(animation)
  if animation == "attack" then
    self.animation = "idle"
  end
end
```

A slow tick that passes several frames reports each one in order, and one tick counts at most half a second. Inside a handler, `self.frame` is the reported frame. Setting `frame` from a script moves there silently, and reporting continues with the next frame playback reaches.

`self:stop()` in a handler holds the sprite on the reported frame, and that frame's `onFrameEvent` still runs. `start()`, a new `animation` or `sprite`, or a new `frame` ends the remaining events of that pass. So does opening a menu or a modal, or closing one.

Events come from sprites whose frames are advancing, including hidden and disabled sprites. Stopped, paused, and finished sprites stay silent, as do sprites behind a modal and a scene with every viewer hidden.

A handler that raises an error is written to the console once, and that handler stays off for that sprite until the menu opens again. The sprite's other handlers keep running.

Another script can assign these functions, which is how a sprite added with `new.sprite` gets them. Here `Sprites/Puff` has loop off in its default animation, so the sprite removes itself after playing once:

```lua
local puff = game.currentMenu.new.sprite("Sprites/Puff", "puff")

function puff.onFinish(animation)
  puff:remove()
end
```

## Colliders

A collider is a box the game does not draw. The editor draws its outline. Square fills the component's box. Circle is the ellipse that fills that same box. A negative width or height uses the mirrored box, the same one the picture uses. `tags` is the list of names on it, such as `{"solid", "hurt"}`. `shape` is `"square"` or `"circle"`. `enabled` starts true. `false` skips that collider, and a collider inside a disabled composite is skipped too. Hiding a collider does not skip it.

`collider:collisionWith(tags)` returns the other colliders on the same canvas that overlap this one and have any of those tags. An empty list means nothing overlapped. A collider does not report itself. Each result has `collider`, `x`, and `y`. `x` and `y` are that collider's position in the menu's pixels, or the scene's pixels, whichever canvas they share.

`menu:collisionAt(x, y, tags)` returns the colliders on that menu that contain the point. `scene:collisionAt(x, y, tags)` does the same in scene pixels. `composite:collisionAt(x, y, tags)` does the same in that composite's pixels. A menu does not see colliders inside a scene viewer, and a scene does not see colliders on the menu. Two viewers of one scene share that scene's colliders, so a hit is reported once.

```lua
function onUpdate(dt)
  local nextX = self.hero.x + 4
  self.hero.x = nextX
  if #self.hero:collisionWith({"solid"}) > 0 then self.hero.x = nextX - 4 end
end
```

## Components

Fields are set with a dot. Calls use a colon. A script can set text, numbers, `true`, `false`, `nil`, and lists of text. Setting a field the component does not have is an error, and the value stays as it was.

`self:click()` on a button, image, or sprite runs that component's `onInteract`.

Every component has `color`, such as `"#ff8800"`. `"#ffffff"` leaves the component unchanged. Any other color tints what that component draws. On a button, that tint colors the button image, and the words stay at the button's text color. A label, a panel, and the other components tint their text along with the rest of the drawing. A composite's color tints the pieces inside it. A piece can set its own color as well, and the two colors combine. A button inside a composite still draws its words in the button's text color.

```lua
self.color = "#66ccff"
```

Every component has `type` and `name`. `type` is `"button"`, `"image"`, and so on. `name` is the name from the editor. Neither can be set.

Every component has `x`, `y`, `width`, and `height`. They start at the rectangle chosen in the editor, measured in that same pixel grid, and they can be negative or sit outside the canvas. Setting them moves or resizes the component for this visit. A negative width flips it left to right, and a negative height flips it top to bottom. A piece moves inside its composite. A slot moves on the menu. `nil` puts that value back where the editor placed it. Opening the menu again does the same. A Z field has no box, so those four cannot be set on it. A frame places its children. Reading `x` and `y` returns that place. Writing them is an error: `A frame places this component.` The cross size of a vertical or horizontal frame is stretched unless cross alignment says otherwise, and writing the stretched size is the same error. A fixed grid cell stretches both sizes. A content grid keeps both.

Every component has `enabled`. It starts `true`. `false` means the player cannot click or edit it. A composite or a Z field also skips the pieces inside it. `nil` restores the saved value.

```lua
self.hero.x = self.hero.x + 4
```

Every component has `visible`. It starts `true`. `false` hides that component and ignores clicks on it. A hidden composite hides the pieces inside it. `nil` restores the value chosen in the property editor.

```lua
self.visible = false
```

## Pointer

`game.getMousePosition()` returns the pointer as a table with `x` and `y`, in the pixels of the menu on top. A modal uses that modal's pixels. The same call on a canvas uses that canvas's pixels:

```lua
local point = game.getMousePosition()
local here = self:getMousePosition()
```

`self:getMousePosition()` works on a menu, a scene, and a composite. On a menu it matches `game.getMousePosition()` while that menu is the one on top. On a composite it is that copy's own pixels, so it lines up with a piece's `x` and `y`. On a scene it is scene pixels, through the Scene viewer the pointer is over. When the pointer is over none of that scene's viewers, it uses the viewer on top. It is nil when the pointer is outside the game, or when that scene has no viewer.

A piece's `x` and `y` are already in its canvas. Adding those to the slot's `x` and `y`, then subtracting the composite's origin, matches the menu only when the slot is the same size as the composite canvas. A larger or smaller slot scales the canvas to fit, and a slot with a different shape leaves a margin around that canvas. `getMousePosition` includes the scale, the margin, the origin, and a flip.

`onMouseDown` runs when the pointer presses a component or a canvas. `onMouseUp` runs when it is released over one. `onMouseEnter` and `onMouseLeave` run when the pointer crosses that edge. The component on top receives the event, then the canvas it sits in, from the inside out, and then the menu. A hidden component is skipped. A disabled component is skipped, and a disabled composite or Z field skips what is inside it. A collider is not a pointer target. A Z field has no box, so the pieces inside it receive the event. While a modal is open, the menu behind does not receive these events.

```lua
function onMouseDown()
  local point = self:getMousePosition()
  self.hero.x = point.x
  self.hero.y = point.y
end
```

### Z field

A Z field is a layer in the component list. It has no position of its own. Pieces before it draw behind every component inside it, and pieces after it draw in front of all of them. Two Z fields do not mix.

A component inside the field keeps this canvas's pixels. `z` is its draw order in that field. A higher number draws in front. An equal number keeps the order in the field. The number in the inspector is the start, and a script can change it for this visit. `nil` restores the inspector value.

```lua
self.hero.z = self.hero.y
```

Setting `z` on a component that is not directly inside a Z field is an error. Give the field a script id to reach it.

```lua
local mark = self.layer.new.label("Hi", "mark")
mark.z = mark.y
```

`game.currentMenu.hero` still finds a component stored in the field, and the same is true on a modal, a scene, and a composite. A collider in the field collides on that canvas. Hiding the field hides its components. Its color tints them. Those components are still reached by name.

A composite or scene viewer in the field is one depth. The pieces inside it stay together and do not mix with the other components in the field. A scene viewer's contents stay on the scene. A Z field cannot contain another Z field.

### Text block

A text block shows text. A newline in the text starts a new line. There is no call that appends. Set `text`.

| Field | Value |
| --- | --- |
| `text` | The words. |
| `panel` | A panel path. |
| `scrollable` | `true` scrolls. `false` clips. It starts on. |
| `scrollTo` | `"start"` or `"end"`. The block opens on that edge. A later change keeps a reader who is still on it, and leaves a reader who has moved away. |

The words start at the top left. Font, size, and color match a label.

### Frame

A vertical frame, a horizontal frame, and a grid frame store children and have a box. A child's script id is reached through the frame: `self.frame.mark`. `parent` inside the child is the frame. `frame.new.label("Hi", "mark")` adds a child for the visit. The children run `onLoad` first, then the frame. Nested frames are allowed. A frame cannot hold a Z field.

The frame places its children. Reading `x` and `y` returns that place, in the frame's pixels. Writing `x` or `y` fails. A vertical frame keeps each child's height and stretches the width unless `alignCross` is not `"stretch"`. A horizontal frame keeps the width and stretches the height the same way. Writing the stretched size fails.

| Field | Value |
| --- | --- |
| `scrollable` | `true` scrolls when the contents are larger than the frame. `false` clips. It starts on. A frame opens at the start. |
| `gap` | Space between children, in pixels. |
| `padding` | Space inside the frame, in pixels. |
| `alignMain` | `"start"`, `"center"`, `"end"`, or `"space-between"` along the scrolling direction. |
| `alignCross` | `"start"`, `"center"`, `"end"`, or `"stretch"` across it. |
| `count` | Columns on a vertical frame, or rows on a horizontal frame. |
| `panel` | A panel path. When one is set, it draws the frame. |
| `frameStyle` | CSS for the frame when no panel is set. `&:hover`, `&:focus`, and `&:disabled` are the nested blocks. |

A vertical frame scrolls on height. A horizontal frame scrolls on width. Along the main direction a child keeps its own size. The cross direction stretches into the frame unless `alignCross` says otherwise. When the contents fit, `alignMain` offsets the stack. When they overflow, the frame scrolls from the start.

### Grid frame

Each child has a row and a column. Row 1, column 1 is the first cell. `flow` is `"row"` or `"column"`. It only chooses the earliest empty cell for a new child and for a child that was displaced. Changing `flow` does not move children who already have a cell. Removing a child leaves a hole.

`mark:setPosition(row, column)` moves that child. A number below 1 is an error. Calling it on a component that is not inside a grid is an error. The same cell changes nothing. An empty destination leaves the old cell empty. An occupied destination moves that occupant to the earliest empty cell, counting the mover's old cell, and does not push anyone else.

`sizing` is `"content"` or `"fixed"`. Content makes a column as wide as its widest child and a row as tall as its tallest, and the child keeps its size. An empty column or row in that span uses the widest or tallest so the cells stay aligned. Fixed uses `cellWidth` and `cellHeight` and stretches each child to the cell. The grid scrolls on both axes.

### Button

| Field | Value |
| --- | --- |
| `text` | The label. |
| `enabled` | `true` or `false`. `false` shows the disabled image and ignores clicks. |
| `button` | A button path, such as `"ui/Continue"`. |
| `defaultImage` | An image path. |
| `pressedImage` | An image path. |
| `disabledImage` | An image path. |

```lua
self.text = "Continue"
self.enabled = false
self:click()
```

### Image

| Field | Value |
| --- | --- |
| `image` | An image path, such as `"characters/Hero"`. |

```lua
self.image = "characters/Hero"
self:click()
```

### Panel

| Field | Value |
| --- | --- |
| `panel` | A panel path, such as `"ui/Frame"`. |

A panel does not take clicks and has no hook of its own.

### Label

| Field | Value |
| --- | --- |
| `text` | The label. |
| `panel` | A panel path. |

The player cannot edit a label. Left, middle, right, top, center, and bottom are chosen in the inspector.

### Meter

| Field | Value |
| --- | --- |
| `value` | A number, kept between `min` and `max`. |
| `min` | The lowest number. |
| `max` | The highest number. |
| `panel` | A panel path. |

The player cannot drag a meter. Setting `value` clamps it to the range.

### Text and text area

| Field | Value |
| --- | --- |
| `value` | The text. |
| `panel` | A panel path. |

`onChange` runs when the player edits the text.

### Toggle

| Field | Value |
| --- | --- |
| `value` | `true` or `false`. |
| `text` | The label. |
| `panel` | A panel path. |

`onChange` runs when the player switches it.

### Toggle group

| Field | Value |
| --- | --- |
| `value` | In One mode, the id of the selected option, or `nil`. In Any mode, a list of option ids. |
| `panel` | A panel path. |

The id is the identity of that option, not the label the player reads. `onChange` runs when the player changes the selection.

```lua
self.value = { "opt-a", "opt-b" }
```

One mode takes a single id. Any mode takes a list. An id that is not in the group is an error.

### Slider

| Field | Value |
| --- | --- |
| `value` | A number, kept between `min` and `max`, and stepped by the slider's step. |
| `min` | The lowest number. |
| `max` | The highest number. |
| `panel` | A panel path. |

`onChange` runs when the player moves the slider. A script can set `value`, `min`, and `max`. The step stays as it was saved.

### Dropdown

| Field | Value |
| --- | --- |
| `value` | The id of the selected option, or `nil` when nothing is selected. |
| `panel` | A panel path. |

The id is the identity of that option, not the label. An id that is not in the list is an error. `onChange` runs when the player picks an option.

### Page viewer

| Field or call | What it does |
| --- | --- |
| `book` | A book path. Setting it clears the page's inputs. |
| `page` | A chapter and page, written `"Chapter/Page"`. Setting it clears the inputs. |
| `panel` | A panel path. |
| `viewer:load(bookPage)` | Shows that book and page. A missing page is an error and the viewer stays on the page it already had. |
| `viewer:load(book, "Chapter/Page")` | Shows that page from a book path. |
| `viewer:get("Field")` | The page data for the loaded page. An asset field is that asset's path. A Book+Page field has `book` and `page`. |
| `viewer:getInput("key")` | The text in a field or dropdown on the page. |
| `progressive` | `true` streams the page in. `false` shows it all at once. |
| `scrollable` | `true` lets the page scroll. `false` hides whatever does not fit. It starts on. |
| `scrollTo` | `"start"` or `"end"`. A page opens on that edge. A later change keeps a reader who is still on it, and leaves a reader who has moved away. It starts as `"start"`. |
| `rate` | Characters per second while the page is streaming. |
| `finished` | `true` when the page has finished streaming. It cannot be set. |
| `viewer:start()` | Turns streaming on and begins again from the first character. |
| `viewer:stop()` | Pauses where it is. |
| `viewer:resume()` | Continues after `stop()`. A finished page stays finished. |
| `viewer:finish()` | Shows the rest of the page immediately. |

`onChange` runs when the player edits a text field or dropdown on the page. It does not run for `load`.

A page viewer can stream its text. Progressive text is off until the viewer turns it on. While it is on, showing a page starts from the first character and reveals the rest at `rate` characters per second. An image, text field, or dropdown appears when the stream reaches it. An image's height is set on the page, in lines of the page text, and its width follows the picture. It is not a script value. `finished` is `true` once every character is visible, and also when progressive text is off. `start()` begins again from the first character. `stop()` pauses. `resume()` continues from the pause. `finish()` shows whatever is left. A click does not skip ahead. The menu editor shows the whole page. The game view and an exported game stream it.

```lua
function onLoad()
  game.currentMenu.reader.progressive = true
  game.currentMenu.reader.rate = 30
end
```

```lua
function onInteract()
  if game.currentMenu.reader.finished then
    game.openMenu("rooms/Next")
  else
    game.currentMenu.reader:finish()
  end
end
```

`load` takes a book and page, or a book path and a path with one slash. The chapter name and the page name have to match exactly. After `load`, `book` is that book's path and `page` is the path you passed. The inputs go back to their defaults.

```lua
game.currentMenu.reader:load("Books/Journal", "Chapter 1/Page 1")
local choice = game.currentMenu.reader:getInput("choice")
```

`get` with no page says `No page is loaded.` An unknown field says `No field "..."`. An unknown input says `No input "..."`.

A page can have its own script. Showing the page runs `onLoad`. `parent` is the page viewer for the whole script, so the script can read the page and leave functions on the viewer for the menu to call later. A script that still writes `function onLoad(parent)` receives that same viewer.

```lua
function onLoad()
  function parent:submit()
    game.state.choice = parent:getInput("choice")
  end
end
```

```lua
game.currentMenu.reader:load("Books/Journal", "Chapter 1/Page 1")
game.currentMenu.reader:submit()
```

`book`, `page`, `panel`, `load`, `get`, and `getInput` stay the viewer's own fields. `page` is still the `"Chapter/Page"` path. Any other name can hold a function. Setting a new name to anything except a function is an error.

Showing a page clears the functions the previous page left on that viewer, then runs the new page's `onLoad`. That happens when the menu is prepared, before the menu's own `onLoad`, for the page already on the viewer. It also happens at the end of `load`, when a script sets `book` or `page`, and when the player goes Back or Forward. Back and Forward do not run the menu's `onLoad` again.

A page may call `parent:load` on itself or on another page. The new page's `onLoad` finishes before the first one continues, so a redirect belongs at the end of `onLoad`. An error in `onLoad` is logged as `Page Name onLoad` and the page stays loaded. An error inside a function the page attached reaches the menu script that called it.

An empty page script does nothing. A script that does not define `onLoad` is logged. `local function onLoad` does not count. The menu preview does not run page scripts.

A text field starts as `""`. A dropdown starts as its first option, or `""` when it has none. The dropdown's value is the option text, which is different from a menu dropdown's option id. The look of those fields is set in Style, on the page viewer, and on the field. It is not a script value.

## Collections

`game.loadCollection(path)` reads the collection and returns a working copy for this play session. Loading it again, including after a play reset, sees the saved file, not the earlier copy. Keep the copy on `game.state` if later menus should see the same changes.

```lua
game.state.items = game.loadCollection("Collections/Items")
```

The copy is changed only through the colon calls below. `items.extra = 1` is an error. `items.type` is `"collection"` and `items.path` is the path passed to `loadCollection`. Both are read-only.

Fields are text or `true`/`false`. The field name in the script is the name from the template. One field is the master key. A missing text value reads as `""`. A missing boolean reads as `false`. The text `"false"` stays text, so a boolean field can be used in `if`.

| Call | What it does |
| --- | --- |
| `items:get(masterKey)` | The entry, or `nil` when the key is missing or the wrong type. |
| `items:find(fieldName, value)` | A list of entries whose field matches exactly. The list is empty when nothing matches. An unknown field is an error. |
| `entry:get(fieldName)` | That field's text or boolean. |
| `entry:set(fieldName, value)` | Writes one field. |
| `items:set(masterKey, fieldName, value)` | The same write, looked up by master key. |
| `items:add(masterKey)` | Adds an entry and returns it. Every other field starts at `""` or `false`. |
| `items:remove(masterKey)` | Removes the entry. |
| `entry:remove()` | Removes that entry. |
| `items:save()` | A string of the changes. Nothing is written to disk. |
| `items:load(saved)` | Replaces the changes on this copy with that string. |

The master key cannot be changed. To give an entry a new key, copy the fields, remove the old entry, and add a new one.

`add` requires a master key. A blank text key is an error. A key that is already in use is an error. After an authored entry is removed, `add` may use that key again. The save then lists the authored entry as removed and the new entry as added.

An authored entry stays in the collection file and is marked removed. An entry the script added is dropped from the copy. `get` and `find` skip removed entries. A removed entry then says `That entry has been removed.` A missing key on `set` or `remove` says `No entry for that master key.`

`save` keeps every `set`, including a value that was set back to the authored value. Loading that string overwrites a later change. Boolean values stay booleans, so `false` is not the text `"false"`.

```lua
local sword = game.state.items:get("Iron Sword")
sword:set("Rare", false)
local saved = game.state.items:save()
game.state.items:load(saved)
```

A save that is not valid JSON, or is not a collection save, is an error and the working copy stays as it was.

`find` compares with `==`. A boolean `false` matches only a boolean `false`. The list is numbered from 1:

```lua
local rares = game.state.items:find("Rare", true)
local first = rares[1]
```

## Books

A book stays as authored. A script shows a page on a page viewer and reads the loaded page. Player progress belongs in `game.state` or in a collection.

```lua
game.currentMenu.reader:load("Books/Journal", "Chapter 1/Page 1")
if game.currentMenu.reader:get("Rare") == false then
  game.currentMenu.play.text = "A common page"
end
```

`viewer:load(bookPage)` shows that book and page. `bookPage` comes from a Book+Page field. `viewer:load(book, "Chapter/Page")` shows that page from a book path. `viewer` is the page viewer, such as `game.currentMenu.reader`. A missing book or page is an error and the viewer stays on the page it already had. The page's inputs go back to their defaults, and the page's `onLoad` runs.

The path is `"Chapter name/Page name"`, with one slash. Names match exactly, including capitals. A missing page says `No page at "..."`.

`viewer:get("Field")` returns that field's text, true/false, asset path, or book and page. A page that does not set the field returns its default. A text default starts as `""` and a true/false default starts as `false`. A menu, button, image, audio, script, panel, collection, book, composite, scene, tileset, or sprite field is the path of the chosen asset, such as `"characters/Hero"`. Nothing chosen is `""`. A Book+Page field is a value with `book` and `page` when both are chosen. Otherwise it is `""`. An unknown field says `No field "..."`.

```lua
self.image = game.currentMenu.reader:get("characterImage")
local story = game.currentMenu.reader:get("Story")
game.currentMenu.reader:load(story)
```

Page data is authored. A script reads it. It does not write it.

## Scripts inside a page

A condition and an evaluate each have their own script. They see `game`, and `self` is the page viewer, so they can call `self:get`, `self:getInput`, and `self:load`.

A condition uses `visible`. The block is shown only when `visible` returns `true`. Anything else hides it, including `false` and a missing function.

```lua
function visible()
  return game.state.quest == "started"
end
```

An evaluate uses `value`. The insert is replaced by the text it returns. A number becomes its digits. `true` becomes `"true"` and `false` becomes `"false"`.

```lua
function value()
  return self:getInput("name")
end
```

Both run when the page is shown, and again when the player edits an input on that page. A script error is written to the console. On an error, the condition hides and the evaluate is empty. The menu preview shows the inserts and does not run these scripts.

A mixin is a reusable insert. The script lives on the mixin asset, and each place it is used stores the text typed into its inputs. `value` returns the text that replaces the insert. `self` is the page viewer. An input is a line at the top of the script, before any other code:

```lua
---@input speaker
---@input title
function value()
  return speaker .. " said, \"" .. title .. "\""
end
```

Inside `value`, that name is the typed text, or `""` when the field is empty. Inline mixins join the paragraph, and each newline in the result becomes a space. A paragraph mixin is its own line and keeps its newlines and the alignment of the paragraph it was inserted into. It runs when the page is shown, and again when the player edits an input on that page. A script error leaves that spot empty and is written to the console. The page editor and the menu preview show the mixin and do not run it.

## The console

`print("hello")` writes `hello`. Several arguments are separated by tabs.

Errors from the script, and errors from calls such as a missing menu or a bad field name, are written there too. The message names the menu or component and the hook, for example `Town onLoad`.

## Lua that comes with the game

The usual Lua names are available: `type`, `tostring`, `tonumber`, `pairs`, `ipairs`, `pcall`, `error`, `select`, `next`, `assert`, and `xpcall`.

`string`, `math`, `table`, and `utf8` are the standard libraries.

`math` includes `abs`, `ceil`, `floor`, `huge`, `max`, `min`, `pi`, `random`, `randomseed`, and `sqrt`.

`string` includes `byte`, `char`, `find`, `format`, `gmatch`, `gsub`, `len`, `lower`, `match`, `rep`, `reverse`, `sub`, and `upper`.

`table` includes `concat`, `insert`, `remove`, `sort`, and `unpack`.

`utf8` includes `char`, `codepoint`, `codes`, `len`, and `offset`.

There is no `io`, `os`, `debug`, `package`, or `coroutine`. `dofile`, `loadfile`, `load`, and `require` are not available. A script cannot read the disk. Saving for the player, beyond the collection string from `:save()`, is not part of this set yet.
