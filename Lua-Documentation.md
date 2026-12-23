# Lua

Scripts in Peach are Lua. The same names work in the editor and in an exported game.

A script error goes to the game console. The game keeps running.

## Scripts

A menu, scene, composite, or component can use a script asset, a local script, or both. The asset runs first. The local script runs second, so a function with the same name replaces the one from the asset.

A script checked **Global** runs when play starts, before the entry menu. Its functions are available to every script. Properties lists those scripts under Load order. A later global script replaces a function of the same name. A menu, scene, composite, or component that defines the same name uses its own while that script runs.

Hooks have to be global functions:

```lua
function onLoad()
end
```

`local function onLoad()` does not run. `local function` stays in that file.

### Properties

A component script or a composite script can declare properties at the top, before any other code:

```lua
---@property targetPage bookPage "Next Page"
```

The script reads `targetPage`. The sidebar shows `Next Page`. A line of code ends the list.

| Type | Starts as | Notes |
| --- | --- | --- |
| `string`, `text` | `""` | The same type. |
| `integer` | `0` | A fraction is cut toward zero. |
| `float` | `0` | A number. |
| `boolean` | `false` | |
| `bookPage` | `""` | A table with `book` and `page` when both are chosen. Pass it to `viewer:load`. |
| `menu`, `button`, `image`, `audio`, `script`, `panel`, `collection`, `book`, `composite`, `scene`, `tileset`, `sprite` | `""` | The asset path, such as `"characters/Hero"`. |

The value is stored on the placed copy. Two copies of one composite can hold different values. Edit a composite's properties on its slot. Edit a piece's properties on that piece. A menu script does not declare properties.

If the script asset and the local script use the same property name, the local script wins. Assigning the name while the game is playing does not change the editor value. `local targetPage` hides the property.

### Paths

A path is text from the project folder, without the file suffix.

| File | Path |
| --- | --- |
| `rooms/Main Menu.menu.json` | `"rooms/Main Menu"` |
| `Collections/Items.collection.json` | `"Collections/Items"` |
| `Books/Journal.book.json` | `"Books/Journal"` |
| `Sprites/Walker.sprite.json` | `"Sprites/Walker"` |

The same form is used for images, buttons, panels, audio, scenes, and composites. A path that does not match an asset of the right kind is an error, and the current value stays. Setting a path to `nil` shows the saved asset again.

## Names

| Name | What it is |
| --- | --- |
| `game` | The play session. |
| `self` | The object whose script is running. |
| `parent` | The canvas or frame that holds this component. `nil` on a menu or a scene. |
| `print(...)` | Writes to the game console. |

`print` writes strings. Anything else is printed as `?`.

`parent` is the menu, scene, composite copy, or frame. A piece in a Z field has the canvas, not the field. `parent.parent` continues outward. `parent` and `new` cannot be a script id or a property name.

## When scripts run

A visit starts when a menu opens. Script changes last for that visit. `game.openMenu` and coming back start a fresh visit. Back and Forward restore the visit, including those changes. They do not run `onLoad` or `onShow`.

`game.state` lasts for the play session. Start begins a session. Stop ends it. Restart starts a new session with an empty `game.state`.

| Event | Runs when | `self` |
| --- | --- | --- |
| `onLoad()` | The object opens. | That object. |
| `onShow()` | A composite copy or a scene is shown. Back does not run it again. | That copy or scene. |
| `onUpdate(dt)` | Every frame while it is on screen. `dt` is seconds since the last frame. A long pause counts as `0.1`. | That canvas or copy. |
| `onInteract()` | The player clicks a button, image, or sprite. | That component. |
| `onChange()` | The player edits an input. A script setting the value does not run it. | That component. |
| `onMouseDown()`, `onMouseUp()`, `onMouseEnter()`, `onMouseLeave()` | The pointer presses, releases, enters, or leaves. | That component or canvas. |
| `onFrame`, `onFrameEvent`, `onLoop`, `onFinish` | A sprite animation plays. See [Sprites](#sprites). | That sprite. |

Order on a menu: pieces, then composites from the inside out, then the menu. A component on a scene runs before the scene. A component added with `new` runs `onLoad` before the call returns.

A hidden composite still runs `onLoad`, `onShow`, and `onUpdate`. A modal pauses the menu behind it, including its composites and scenes. An `onUpdate` error is written once, and that `onUpdate` stops until the menu opens again.

`onInteract` does nothing when the component is hidden, or when a button or sprite has `enabled` set to `false`.

## game

| Name | What it does |
| --- | --- |
| `game.currentMenu` | The menu in back. A modal does not replace it. |
| `game.currentModal` | The modal on top, or `nil`. |
| `game.state` | A table kept for the play session. It starts empty. |
| `game.openMenu(path)` | Opens that menu and runs its `onLoad`. Also closes any modal. |
| `game.openModal(path)` | Opens a menu over the current one. |
| `game.closeModal(modal)` | Closes that modal and any modal above it. |
| `game.loadCollection(path)` | Returns a working copy of a collection. |
| `game.registerKey(key, event, fn)` | Listens for a key while this menu is on screen. |
| `game.keyDown(key)` | `true` while that key is held. |
| `game.getMousePosition()` | Pointer `x` and `y` on the menu on top. |
| `game.audio(name)` | A reusable audio player. The same name returns the same player. |
| `game.playSound(path)` | Plays an audio path once. A second argument sets the volume. |
| `game.volume` | Game volume, from 0 to 1. |
| `game.stopAudio()` | Stops every player and one-shot. |
| `game.pauseAudio()` | Holds the plays that are going. |
| `game.resumeAudio()` | Continues only the plays that `pauseAudio` held. |
| `game.saveSlot(index, image)` | Saves the session. `image` is optional. |
| `game.loadSlot(index)` | Loads that session. |
| `game.slotInfo(index)` | `image` and `time`, or `nil` when the slot is empty. |
| `game.customSaveSlot(index, values, details)` | Stores two tables the script chooses. |
| `game.customLoadSlot(index)` | Returns the values table. |
| `game.customSlotInfo(index)` | Returns the details table, or `nil`. |
| `game.importSaves()`, `game.exportSaves()` | Read or write every save slot. |
| `game.importCustomSaves()`, `game.exportCustomSaves()` | Read or write every custom slot. |

### Menus and modals

`game.openMenu` on the menu that is already open starts that visit over. A missing menu is an error, and the current menu stays.

A modal runs its own `onLoad`. The menu behind stays put. During the modal, its components are `game.currentModal.ok`. Opening the modal that is already on top starts that visit over. Clicks on the dimmed area do nothing. Opening or closing a modal does not add a Back or Forward step. Leaving the menu drops its modals.

```lua
function onInteract()
  game.openModal("rooms/Confirm")
end
```

### Keys

`event` is `"down"` or `"up"`. Down runs once when the key is pressed. Up runs when it is released. The function receives no arguments. `nil` removes that binding. Registering the same key and event again replaces the function.

Key names are `BTN_A` through `BTN_Z`, `BTN_0` through `BTN_9`, `BTN_NUMPAD0` through `BTN_NUMPAD9`, `BTN_F1` through `BTN_F12`, and names such as `BTN_SPACE`, `BTN_ENTER`, `BTN_LEFT`, `BTN_RIGHT`, `BTN_UP`, and `BTN_DOWN`. `registerKey` also accepts the code string, such as `"KeyA"`. `BTN_A` is the A key even when Shift is held.

A new menu starts with no keys. Register them in `onLoad`. A scene or composite registers keys in `onShow`. Back and Forward bring back the keys from that visit. While a modal is open, only the modal's keys run. Keys do nothing while a text field or other input is focused, and `keyDown` is `false` then.

```lua
function onLoad()
  game.registerKey(BTN_SPACE, "down", function()
    game.currentMenu.play.text = "Go"
  end)
end
```

### Pointer

`game.getMousePosition()` uses the pixels of the menu on top. A modal uses that modal's pixels. `self:getMousePosition()` on a menu, scene, or composite uses that canvas's pixels. On a scene it is `nil` when the pointer is outside the game, or when that scene has no viewer.

The component on top receives a mouse event, then the canvas it sits in, then the menu. A hidden or disabled component is skipped. A collider is not a pointer target. A Z field has no box, so the pieces inside it receive the event. The menu behind a modal does not receive these events.

### Audio

There is one audio asset. `game.audio` is a reusable player. `game.playSound` plays once and goes away.

| Player | What it does |
| --- | --- |
| `sound` | An audio path, or `nil` to clear it. Changing it while playing starts the new file. |
| `loop` | `true` or `false`. |
| `volume` | 0 to 1. |
| `time` | Position in seconds. |
| `duration` | Length in seconds. Read only. |
| `playing`, `paused` | Read only. |
| `:play()` | Starts from the beginning. |
| `:pause()` | Holds the position. |
| `:resume()` | Continues. |
| `:stop()` | Stops and returns to the start. |
| `:fade(volume, seconds)` | Moves the volume over that time. A fade to 0 stops the player. |

Music keeps going when the menu changes, until a script stops it. Stop, Restart, and loading a save stop audio. A load then puts back the reusable players from that slot. One-shots are not saved.

`pauseAudio` holds plays that are going. A play started during that hold starts immediately. In the editor, Pause and leaving the Game tab use the same hold. The first click or key unlocks audio in the browser.

```lua
local theme = game.audio("theme")
theme.sound = "music/Theme"
theme.loop = true
theme:play()
```

### Saves

Slot indexes start at 1. There is no fixed number of slots.

`game.saveSlot` stores `game.state`, the current menu, the menus behind it, and every persistent scene that has already been shown. It leaves out menus waiting on Forward, and any open modal. The image path becomes the slot's icon.

`game.loadSlot` closes any modal and runs `onLoad` on the current menu. Menus further back keep their saved changes. An empty slot is an error.

`game.slotInfo(index).time` is the computer's local time, as text such as `"2026-10-25T08:00:00"`.

Custom slots are separate. `customLoadSlot` on an empty slot is an error. Import and export open a file picker. Cancel leaves the slots as they are.

A save keeps `nil`, booleans, numbers, strings, and tables. A list uses indexes 1, 2, 3 with nothing skipped. Functions, menus, components, and collection entries are left out. A table that refers to itself is an error. A collection is stored as its path plus the changes from `:save()`. A book is stored by its path. A page is stored by its book and its `"Chapter/Page"` path.

## Objects

A script id is the Lua name of a component. It has to be a Lua name. Two components on the same canvas cannot share one. `new` is reserved.

```lua
game.currentMenu.play.text = "Move Forward"
```

A composite is reached by its slot. Its children are fields of that slot:

```lua
game.currentMenu.foo.bar.text = "Ready"
self.bar.enabled = false
```

A child name wins over a field or function of the same name. Two copies of one composite keep separate values.

A name assigned without `local` belongs to that object. Another script can read it and change it:

```lua
-- On the menu
skillSelected = "Wait"

-- From a button
game.currentMenu.skillSelected = "Attack"
```

A `local` stays in the script that wrote it. A built-in field, such as `text`, stays as it is.

A function on a menu or a scene is called with a colon. Inside it, `self` is that canvas:

```lua
game.currentMenu:paint()
```

A function on a composite or any other component is called with a dot. Inside it, `self` is that object:

```lua
game.currentMenu.foo.paint()
self.mark.greet("Hi")
```

`local function` stays private. A field such as `text` or `click` wins over a function of the same name.

### Adding components

`new` adds a component for this visit. The saved file stays as it is.

```lua
local player = game.currentMenu.new.composite("Composites/Player", "player")
player.x = 50
player.y = 50
```

| Constructor | Argument |
| --- | --- |
| `composite`, `image`, `button`, `panel`, `sprite` | Asset path. |
| `scene` | Scene path. Adds a scene viewer. |
| `label`, `text` | The text. |
| `collider` | `"square"` or `"circle"`. |

The script id is optional. Leave it out and the name comes from the asset, with `player2` when `player` is taken. The component starts at `0, 0`, on top, at the asset's own size.

The same `new` table is on a scene, a composite copy, a scene viewer, a Z field with a script id, and a frame. A frame's `new` adds a child. A canvas `new` does not add a frame. A scene viewer adds to the shared scene. `player:remove()` takes off a component a script added.

## Canvases

A menu, a scene, and a composite copy share these names.

| Name | What it does |
| --- | --- |
| `type`, `name` | Read only. |
| `width`, `height` | Canvas size in pixels. Read only on a menu or a scene. On a composite, these are the slot. |
| `collisionAt(x, y, tags)` | Colliders on this canvas that contain the point and have any of those tags. |
| `getMousePosition()` | The pointer in this canvas's pixels. |
| `new` | Adds a component for the visit. |

A scene also has `onShow`.

### Scene viewer

A scene is shown through a scene viewer. Two viewers of the same scene share one copy for that visit.

| Name | What it does |
| --- | --- |
| `scene` | A scene path. `nil` restores the editor choice. |
| `viewX`, `viewY` | Top-left of the view, in scene pixels. |
| `scale` | A whole number. `2` draws each scene pixel as a 2 by 2 block. |
| `viewWidth`, `viewHeight` | Scene pixels the window shows. Read only. |
| `width`, `height` | The viewer widget, in the menu's pixels. |

The menu reaches a scene component through the viewer: `game.currentMenu.camera.hero`. A click in the viewer lands on the scene component under that pixel.

Mark the scene Persistent to keep that copy when the menu changes. `onLoad` runs the first time a viewer shows it. `onShow` runs on each later menu, so keys belong in `onShow`. A scene that is not persistent starts over on each menu. When every viewer is hidden, that scene's `onUpdate` does not run.

```lua
function onUpdate(dt)
  local view = game.currentMenu.camera
  view.viewX = self.hero.x - view.viewWidth / 2
  view.viewY = self.hero.y - view.viewHeight / 2
end
```

### Composite

Each placed copy runs `onLoad`, then `onShow`, then `onUpdate` while its menu or scene is on screen. The slot does not have its own copies of those functions. A composite's `x` and `y` are where its origin sits. A disabled composite leaves its pieces unclickable.

## Components

Fields are set with a dot. Calls use a colon. Setting a field the component does not have is an error.

| Name | What it does |
| --- | --- |
| `type`, `name` | Read only. `type` is `"button"`, `"image"`, and so on. |
| `x`, `y`, `width`, `height` | The rectangle, in the canvas's pixels. `nil` restores the editor value. A negative width or height flips the picture. |
| `visible` | `false` hides the component and ignores clicks. |
| `color` | A tint such as `"#ff8800"`. `"#ffffff"` leaves it unchanged. |
| `enabled` | `false` means the player cannot use it. A composite, Z field, or frame also skips what is inside. |
| `z` | Draw order inside a Z field. Higher draws in front. |
| `remove()` | Removes a component a script added. |
| `setPosition(row, column)` | Moves a child of a grid frame. |

A Z field has no box, so `x`, `y`, `width`, and `height` cannot be set on it. A frame places its children. Reading `x` and `y` returns that place. Writing them is an error. Writing a size the frame stretches is the same error.

A button's color tints its image. The words stay at the button's text color. A composite's color tints the pieces inside it.

### Button

| Name | What it does |
| --- | --- |
| `text` | The label. |
| `button` | A button path. |
| `defaultImage`, `pressedImage`, `disabledImage` | Image paths. |
| `click()` | Runs `onInteract`. |

### Image

| Name | What it does |
| --- | --- |
| `image` | An image path. |
| `click()` | Runs `onInteract`. |

### Sprite

A sprite component plays one animation from a sprite asset. Components that share a sprite keep their own animation and frame. With Play on open off, the first frame holds until a script plays it.

`x` and `y` are where the animation's origin sits. `width` and `height` size the starting animation. Other animations use that same scale. Switching animations keeps the origin still.

| Name | What it does |
| --- | --- |
| `sprite` | A sprite path. A different sprite starts its default animation and plays. |
| `animation` | The animation name. A different name starts from frame 1 and plays. The current name leaves playback as it is. |
| `frame` | Position in the animation. 1 is the first frame. |
| `playing` | `true` while frames are advancing. Read only. |
| `finished` | `true` after an animation with loop off ends. Read only. |
| `flipX`, `flipY` | `true` mirrors the picture around the origin. |
| `start()` | Plays from frame 1. |
| `stop()` | Holds the current frame. |
| `resume()` | Continues from the held frame. A finished animation stays finished. |
| `click()` | Runs `onInteract`. |

`nil` restores the editor choice for `sprite`, `animation`, `flipX`, or `flipY`. An unknown animation name is an error. Setting `frame` on a finished animation clears `finished` and holds that frame.

```lua
if game.keyDown(BTN_RIGHT) then
  self.hero.animation = "walk"
  self.hero.x = self.hero.x + 60 * dt
else
  self.hero.animation = "idle"
end
```

`new.sprite` uses the default animation's canvas, puts the origin at `0, 0`, and plays.

Sprites advance before `onUpdate`. Pause, leaving the Game tab, and a modal hold them. A hidden sprite keeps advancing. A scene with every viewer hidden holds its sprites.

| Event | When it runs |
| --- | --- |
| `onFrame(frame, animation)` | For each frame playback reaches, including the first frame when play starts. |
| `onFrameEvent(event)` | Right after `onFrame`, when that frame has an event. |
| `onLoop(animation)` | When a looping animation wraps, before `onFrame` for frame 1. |
| `onFinish(animation)` | When an animation with loop off ends. |

A slow tick reports each passed frame in order. Setting `frame` from a script moves there without those events. `stop()` in a handler holds the reported frame, and that frame's `onFrameEvent` still runs. Stopped, paused, and finished sprites stay silent. Another script can assign these functions, which is how a sprite added with `new.sprite` gets them.

```lua
function onFrameEvent(event)
  if event == "step" then
    game.playSound("sounds/Step")
  end
end
```

### Panel, label, meter, and text block

| Component | Names |
| --- | --- |
| Panel | `panel`. A panel does not take clicks. |
| Label | `text`, `panel`. The player cannot edit it. |
| Meter | `value`, `min`, `max`, `panel`. `value` stays between `min` and `max`. |
| Text block | `text`, `panel`, `scrollable`, `scrollTo`. A newline starts a new line. `scrollTo` is `"start"` or `"end"`. |

### Inputs

| Component | Names |
| --- | --- |
| Text, text area | `value`, `panel`. |
| Toggle | `value`, `text`, `panel`. |
| Toggle group | `value`, `panel`. One mode uses an option id, or `nil`. Any mode uses a list of ids. |
| Slider | `value`, `min`, `max`, `panel`. The step stays as saved. |
| Dropdown | `value`, `panel`. `value` is the option id, or `nil`. |

`onChange` runs when the player edits the input. An option id is the option's identity, not the label. An id that is not in the list is an error.

### Page viewer

| Name | What it does |
| --- | --- |
| `book` | A book path. Setting it clears the page inputs. |
| `page` | `"Chapter/Page"`. Setting it clears the inputs. |
| `panel` | A panel path. |
| `load(bookPage)` | Shows that book and page. |
| `load(book, "Chapter/Page")` | Shows that page. |
| `get(field)` | Page data for the loaded page. |
| `getInput(key)` | Text in a field or dropdown on the page. |
| `progressive` | `true` streams the page in. |
| `rate` | Characters per second while streaming. |
| `finished` | `true` when streaming has finished. Read only. |
| `scrollable` | `true` lets the page scroll. |
| `scrollTo` | `"start"` or `"end"`. |
| `start()` | Turns streaming on and starts from the first character. |
| `stop()` | Pauses the stream. |
| `resume()` | Continues after `stop()`. |
| `finish()` | Shows the rest of the page. |

A missing page is an error, and the viewer stays where it was. `load` resets the inputs and runs the page's `onLoad`. `onChange` runs when the player edits a field on the page.

```lua
game.currentMenu.reader:load("Books/Journal", "Chapter 1/Page 1")
local choice = game.currentMenu.reader:getInput("choice")
```

### Tile and tilemap

| Name | What it does |
| --- | --- |
| `tile:setTile(path, column, row)` | Chooses that tileset cell. `0, 0` is the top-left cell. |
| `tile.tileset`, `tile.tileX`, `tile.tileY` | The current choice. |
| `tilemap:getTile(x, y)` | Tileset path, column, and row. `nil` when the cell is empty. |
| `tilemap:setTile(x, y, path, column, row)` | Paints that cell for this visit. |

A merged picture hangs off the chosen cell. A tilemap cell remembers its own tileset. A tile from any tileset is scaled to the map's cell size.

### Collider

The game does not draw a collider. Square fills the box. Circle is the ellipse in that box.

| Name | What it does |
| --- | --- |
| `tags` | Names such as `{"solid", "hurt"}`. |
| `shape` | `"square"` or `"circle"`. Read only. |
| `collisionWith(tags)` | Other colliders on the same canvas that overlap and have any of those tags. |

Each result has `collider`, `x`, and `y`. A collider does not report itself. `enabled` false skips it. Hiding it does not. A menu does not see colliders inside a scene, and a scene does not see colliders on the menu.

### Z field

A Z field is a layer. It has no position. Pieces before it draw behind it, and pieces after it draw in front. A component inside keeps the canvas's pixels. `z` is its order in that field.

Give the field a script id to reach it. `self.layer.new.label("Hi", "mark")` adds a piece inside it. The canvas still finds that piece by its script id. A Z field cannot hold another Z field.

### Frames

A vertical frame, a horizontal frame, and a grid frame place their children. A child's script id is reached through the frame: `self.frame.mark`. `parent` inside the child is the frame. A frame cannot hold a Z field.

| Name | What it does |
| --- | --- |
| `scrollable` | `true` scrolls when the contents are larger than the frame. |
| `gap`, `padding` | Space in pixels. |
| `alignMain` | `"start"`, `"center"`, `"end"`, or `"space-between"`. |
| `alignCross` | `"start"`, `"center"`, `"end"`, or `"stretch"`. |
| `count` | Columns on a vertical frame, or rows on a horizontal frame. |
| `panel` | A panel path. |
| `frameStyle` | CSS used when no panel is set. |
| `new` | Adds a child for the visit. |

A grid frame also has `flow` (`"row"` or `"column"`), `sizing` (`"content"` or `"fixed"`), `cellWidth`, and `cellHeight`. Flow only chooses a cell for a new or displaced child. `mark:setPosition(row, column)` moves a child. Row 1, column 1 is the first cell. An occupied cell moves that occupant to the earliest empty cell.

## Collections

`game.loadCollection(path)` returns a working copy for this play session. Keep it on `game.state` if later menus should see the same changes. The copy changes only through these calls. `items.type` is `"collection"`. `items.path` is the path. Both are read only.

| Call | What it does |
| --- | --- |
| `items:get(masterKey)` | The entry, or `nil`. |
| `items:find(field, value)` | Entries whose field matches exactly. |
| `entry:get(field)` | That field's text or boolean. |
| `entry:set(field, value)` | Writes one field. |
| `items:set(masterKey, field, value)` | The same write, by master key. |
| `items:add(masterKey)` | Adds an entry and returns it. |
| `items:remove(masterKey)` | Removes the entry. |
| `entry:remove()` | Removes that entry. |
| `items:save()` | A string of the changes. Nothing is written to disk. |
| `items:load(saved)` | Replaces the changes on this copy. |

Fields are text or `true`/`false`. A missing text value is `""`. A missing boolean is `false`. The master key cannot be changed. `find` compares with `==`, and the list starts at 1.

```lua
local sword = game.state.items:get("Iron Sword")
sword:set("Rare", false)
```

## Books and pages

A book stays as authored. A script shows a page and reads it. Progress belongs in `game.state` or a collection.

`viewer:get("Field")` returns text, true/false, an asset path, or a book and page. A missing field uses its default. An asset field is the path, or `""`. A Book+Page field is `{ book, page }`, or `""`.

A page script runs `onLoad` when the page is shown. `parent` is the page viewer. The page can leave functions on the viewer for the menu to call. Showing a new page clears those functions. `book`, `page`, `panel`, `load`, `get`, and `getInput` stay the viewer's own names.

```lua
function onLoad()
  function parent:submit()
    game.state.choice = parent:getInput("choice")
  end
end
```

A page text field starts as `""`. A page dropdown starts as its first option, and its value is the option text.

### Conditions, evaluates, and mixins

These scripts see `game`. `self` is the page viewer.

A condition shows its block only when `visible()` returns `true`.

```lua
function visible()
  return game.state.quest == "started"
end
```

An evaluate is replaced by the text `value()` returns.

```lua
function value()
  return self:getInput("name")
end
```

A mixin declares inputs at the top of its script:

```lua
---@input speaker
function value()
  return speaker
end
```

The name is the typed text, or `""`. These scripts run when the page is shown, and again when the player edits an input on that page. The menu preview does not run them.

## Console and Lua

`print("hello")` writes `hello`. Several arguments are separated by tabs. An error names the object and the hook, such as `Town onLoad`.

Available: `type`, `tostring`, `tonumber`, `pairs`, `ipairs`, `pcall`, `error`, `select`, `next`, `assert`, `xpcall`, and the `string`, `math`, `table`, and `utf8` libraries.

Not available: `io`, `os`, `debug`, `package`, `coroutine`, `dofile`, `loadfile`, `load`, and `require`. A script cannot read the disk.
