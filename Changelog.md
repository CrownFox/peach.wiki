## 0.3.0

### Added

- Audio assets import WAV, OGG, and MP3. Scripts play a reusable player with `game.audio("theme")`, or a one-shot with `game.playSound`. Players expose sound, loop, volume, time, duration, playing, paused, play, pause, resume, stop, and fade. `game.volume`, `game.stopAudio()`, `game.pauseAudio()`, and `game.resumeAudio()` control the whole game. Music keeps going across menu changes until a script stops it. Export copies the audio files into `media/`.
- Sprite assets hold named animations. Each animation has its own frames, canvas size, origin, frames per second, and loop setting. Frames come from a single image or from a sprite sheet cut during import. A frame can name an event.
- A sprite component plays one animation on a menu, scene, composite, or frame. The inspector sets the sprite, starting animation, Play on open, and the two flips. The Game tab and the exported game animate it.
- Sprite scripts can set `sprite`, `animation`, `frame`, `flipX`, and `flipY`, and can call `start()`, `stop()`, and `resume()`. `playing` and `finished` can be read. Playback runs `onFrame`, `onFrameEvent`, `onLoop`, and `onFinish`. `new.sprite` adds a sprite for the visit. A save stores each sprite's animation, frame, playing state, and flip.
- The example game's player uses an animated sprite. Walking and standing switch the Walk and Idle animations, and a Step frame event plays a footstep on grass or stone.
- Text blocks show longer text, including newlines, and can scroll. Scroll to chooses Start or End.
- Vertical frames, horizontal frames, and grid frames place their children. A vertical or horizontal frame can scroll. A grid frame stores a row and a column on each child.
- The canvas Add menu is grouped into Graphics, Input, Layout, and Physics.
- Keyboard shortcuts cover the project tree, canvases, sprite frames, the editor workspace, tabs, and play.
- Tabs open in the order they were opened, and that order is remembered. A tab can be dragged to a new place. Closing a tab returns to the tab that was open before it.

### Changed

- The Game tab can start, stop, pause, and resume. Leaving the Game tab pauses a running game. Pause holds audio and sprites that were going.
- A page viewer loads a page with `viewer:load`. The call can take a `bookPage` value, or a book and a page.
- `game.slotInfo` returns the save time in the computer's local time.
- A name a script creates on a menu, component, composite, frame, or scene can be read and changed from another script. A `local` stays in the script that wrote it.
- Font size is a number of that canvas's pixels.
- Canvas outlines, handles, grids, guides, and the resize grip keep their size on screen at every zoom.
- Project files use format version 4, which adds sprites.

### Fixed

- Saves record persistent scenes.
- Inspector inputs keep their value when the field loses focus, and the focused field is easier to see.
- The canvas draws a component that sits outside the visible game region.
- Two Lua values that refer to the same object use the same Lua table.
- Placeholders are left out while the game is running, so a component can stay blank until a script sets its asset.
