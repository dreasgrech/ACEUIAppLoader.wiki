The reference pages are named after the parts of the library. This page goes the other way: from what you want to do, to the part and its page.

## On the screen

| I want to | Use | Read |
| --- | --- | --- |
| show a panel the player can drag | `me.panel` | [The app handle](The-app-handle) |
| run code every frame | `me.panel`, or `loop.start` with no panel | [loop](loop-reference) |
| do something at a fixed rate | `loop.sampler` | [loop](loop-reference) |
| open a window with a title bar | `window.open` | [Windows](Windows) |
| scroll a long list | `scroll.attach` | [scroll](scroll-reference) |
| build a bar, a dial or a graph | plain elements moved with `transform` | [Building controls](Building-controls) |
| let the player resize the panel | `me.scale` | [The app handle](The-app-handle) |

## The player's choices

| I want to | Use | Read |
| --- | --- | --- |
| give the app options | `settings.define` | [An options window for your app](An-options-window-for-your-app) |
| a show/hide key the player can change | a `key` option and `me.toggle` | [The app lifecycle](The-app-lifecycle) |
| any other hotkey | `keys.bind` | [keys](keys-reference) |
| a text box that does not drive the car | `input.bindFocus` | [Taking the keyboard](Taking-the-keyboard) |
| start the app on one HUD only | `"show"` in `app.json` | [The app.json file](The-app.json-file) |

## Remembering

| I want to | Use | Read |
| --- | --- | --- |
| keep a small value across a pause | `me.remember`, `me.recall` | [The app handle](The-app-handle) |
| keep a save across restarts | `persist.updateStore` | [Keeping state](Keeping-state) |
| keep a window open across a pause | `window.reopen` | [Windows that survive a reload](Windows-that-survive-a-reload) |

## The game

| I want to | Use | Read |
| --- | --- | --- |
| read the car, the timing, the session | the game's `Model` objects | [Reading the game's data](Reading-the-game's-data) |
| ask the game for something | `game.request` | [Asking the game](Asking-the-game) |
| tell the player something | `me.notify` | [Showing a notification](Showing-a-notification) |
| ask the player a question | `me.dialog` | [Asking in a dialog](Asking-in-a-dialog) |
| make a screen work with a controller | `nav.section` | [Working with a controller](Working-with-a-controller) |
| add to one of the game's menus | `pages.after`, `pages.button` | [Changing the game's menus](Changing-the-game's-menus) |
| add a section to the UI APPS tab | `pages.settingsSection` | [A section on the UI APPS tab](A-section-on-the-UI-APPS-tab) |

## Other apps

| I want to | Use | Read |
| --- | --- | --- |
| know whether another app is running | `loader.running`, inside `ready` | [loader](loader-reference) |
| offer something to other apps | `shared.register` | [shared](shared-reference) |
| ship several apps as one download | a pack | [A pack of apps](A-pack-of-apps) |

## See also

- [The library at a glance](The-library-at-a-glance): the same parts, by name
- [Recipes for a panel](Recipes-for-a-panel)
- [What the library already does](What-the-library-already-does)

<!-- written by tools/publish_wiki.py from docs/: change it there, not here -->
