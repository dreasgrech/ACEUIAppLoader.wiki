One global, `ACEUIAppLoader` (also `window.ACEUIAppLoader`), with one part per source file. Apps only ever talk to `ACEUIAppLoader.*`.

| Part | What it is for | Reference |
| --- | --- | --- |
| `ACEUIAppLoader` | version, page name, logging and small helpers | [core](core-reference) |
| `.console` | the captured console, kept across HUD reloads | [console](console-reference) |
| `.dom` | making elements, listeners, pressing controls | [dom](dom-reference) |
| `.keys` | hotkeys and recognising keys | [keys](keys-reference) |
| `.scroll` | scrolling a list | [scroll](scroll-reference) |
| `.persist` | the three places to keep state | [persist](persist-reference) |
| `.panel` | a draggable panel that remembers its position | [panel](panel-reference) |
| `.loop` | the frame loop and fixed-rate sampling | [loop](loop-reference) |
| `.shared` | what one app offers another | [shared](shared-reference) |
| `.game` | asking the game something | [game](game-reference) |
| `.nav` | an app's own screen in the game's pad navigation | [nav](nav-reference) |
| `.dialog` | a question in the game's own dialog | [dialog](dialog-reference) |
| `.notify` | a line of text in the game's own notifications | [notify](notify-reference) |
| `.pages` | changing the game's own menus | [pages](pages-reference) |
| `.loader` | finding, loading and starting apps | [loader](loader-reference) |
| `.uiapps` | the loader's section on the UI APPS tab | [uiapps](uiapps-reference) |
| `.names` | noticing a different app under a name. Loader 0.31.0 (not released yet) | [names](names-reference) |
| `.input` | keeping typed keys out of the car | [input](input-reference) |
| `.drawer` | the app drawer | [drawer](drawer-reference) |
| `.window` | draggable windows | [window](window-reference) |
| `.settings` | an options window per app | [settings](settings-reference) |

Each part builds on ones that load before it. The exact load order is `LIB_ORDER` in `tools/build_loader.py`.

Looking for a part by what it does? See [Which part do I need](Which-part-do-I-need).

## Where to start instead

Most apps need only the app handle and a few calls:

- [The app handle](The-app-handle): everything on `me`
- [What the library already does](What-the-library-already-does)
- [The app drawer](The-app-drawer), [Windows](Windows) and [An options window for your app](An-options-window-for-your-app)

<!-- written by tools/publish_wiki.py from docs/: change it there, not here -->
