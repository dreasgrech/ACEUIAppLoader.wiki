`ACEUIAppLoader.window` opens draggable windows. Source: `src/ACEUIAppLoader.window.js`.

| Call | What it does |
| --- | --- |
| `open(id, options)` | opens a window and returns its handle |
| `close(id)` | shuts it; false if it was not open |
| `closeAll()` | shuts every window |
| `toggle(id, options)` | opens or shuts it; true when it ended up open |
| `isOpen(id)` | whether it is open |
| `get(id)` | its handle |
| `ids()` | the ids of the open windows |
| `reopen(id, fn)` | how to open `id` again after a reload |
| `discard(id)`, `discardAll()` | shut without forgetting |
| `container()` | the element windows are placed in |
| `BORDER_PX` | the width of a window's frame |

## The handle

`{ id, root, header, body, close(), setTitle(text), isOpen() }`.

## Placing a window yourself

`container()` is the HUD's `.absolutecenter`. Together with `BORDER_PX` it is what you need to work out a spot.

## See also

- [Windows](Windows)
- [Where a window opens](Where-a-window-opens)
- [Windows that survive a reload](Windows-that-survive-a-reload)

<!-- written by tools/publish_wiki.py from docs/: change it there, not here -->
