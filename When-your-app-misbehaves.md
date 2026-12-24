The app shows, and something about it is wrong. Find what you see below. If nothing shows at all, start with [Trying your app](Trying-your-app).

## It looks wrong

| What you see | The likely cause | Read |
| --- | --- | --- |
| a layout that is fine in a browser and wrong here | the game's engine is not a browser | [What this engine does not do](What-this-engine-does-not-do) |
| a panel drawn under the game's menu | no `z-index` on a menu page | [The menu pages](The-menu-pages) |
| a child wider than its panel | a box's width includes its padding here | [What this engine does not do](What-this-engine-does-not-do) |
| another app's look changed by yours | class names without your prefix | [What this engine does not do](What-this-engine-does-not-do) |

## It forgets, or doubles up

| What you see | The likely cause | Read |
| --- | --- | --- |
| everything reset after pause and resume | the HUD page is loaded again each time | [Being a good neighbour](Being-a-good-neighbour) |
| two of everything after switching off and on | `detach` left what `attach` built | [A complete app, step by step](A-complete-app,-step-by-step) |
| the app still working while switched off | it starts itself; use `me.mount` | [The app lifecycle](The-app-lifecycle) |
| another app's position and settings on a new install | two apps under one name | [Naming your app](Naming-your-app) |

## It is in the wrong place, or missing

| What you see | The likely cause | Read |
| --- | --- | --- |
| shown in free roam and not in a race, or the reverse | its place is set for one HUD | [Apps on the racing and free roam HUDs](Apps-on-the-racing-and-free-roam-HUDs) |
| in the car and not on a menu | the menu page is not in `pages` | [The app.json file](The-app.json-file) |
| a notification that never appears | its priority is below the player's filter | [Kinds of notification](Kinds-of-notification) |
| not outlined when pointed at in the drawer | the drawer cannot tell which elements are yours | [Highlighting your app from the drawer](Highlighting-your-app-from-the-drawer) |

## The keys and the pad go to the wrong place

| What you see | The likely cause | Read |
| --- | --- | --- |
| typing in your text box drives the car | the keyboard was not taken | [Taking the keyboard](Taking-the-keyboard) |
| Escape closes your screen and the game goes back too | Back was not taken | [Joining the game's navigation](Joining-the-game's-navigation) |
| Start pauses the car while your screen is open | the game still gets Menu | [Working with a controller](Working-with-a-controller) |
| your hotkey also does something in the game | a key the player has bound | [Setting types](Setting-types) |

## The game slows down, floods its log, or stops

| What you see | The likely cause | Read |
| --- | --- | --- |
| a lower frame rate with the app on | writing to the page every frame | [Keeping an app fast](Keeping-an-app-fast) |
| the log filling with one warning | `text-transform` in your stylesheet | [What this engine does not do](What-this-engine-does-not-do) |
| the game freezing or closing after a while | SVG rebuilt every frame | [Keeping an app fast](Keeping-an-app-fast) |
| a crash when a command is sent | the game was sent something it does not expect | [Asking the game](Asking-the-game) |

## See also

- [Trying your app](Trying-your-app): reading the log
- [The Dev Console](The-Dev-Console): a line of JavaScript against the live page
- [The UI Profiler](The-UI-Profiler): what each app costs
- [When something is not right](When-something-is-not-right): the players' page

<!-- written by tools/publish_wiki.py from docs/: change it there, not here -->
