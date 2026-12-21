The game's UI is Coherent Gameface, not a browser. These work in Chrome and not here. Each was seen in a released mod.

| In Chrome | Here | Do this instead |
| --- | --- | --- |
| `text-transform` | ignored, with a warning in the log every time | write the text in the case you want |
| `display: inline-block`, `inline-flex` | not supported | use `flex` |
| `:not()` and `:empty` in selectors | not supported; the whole rule is dropped | |
| SVG rebuilt every frame | has crashed the game | build it once, move it with `transform` |
| tooltips (`title`) | do not show | |
| `overflow: auto` scrolling | ignored | `ACEUIAppLoader.scroll` |
| `element.click()` | elements have no `click()` | `ACEUIAppLoader.dom.press` |

## Your CSS is not scoped

Prefix your class names with your app's name.

## See also

- [Testing your mod](Testing-your-mod): the test kit checks several of these
- [What the library already does](What-the-library-already-does)

<!-- written by tools/publish_wiki.py from docs/: change it there, not here -->
