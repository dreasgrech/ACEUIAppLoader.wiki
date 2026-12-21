`ACEUIAppLoader.nav` puts an app's own screen into the game's pad and keyboard navigation. In loader releases after 0.29.1. Source: `src/ACEUIAppLoader.nav.js`.

Start with [Joining the game's navigation](Joining-the-game's-navigation).

| Name | What it is |
| --- | --- |
| `section(owner, options)` | makes a section out of an app's elements; returns a handle |
| `available()` | whether this page has the game's navigation |
| `leaveOwner(owner)` | leaves every section of an app; the loader calls it when it stops one |
| `names()` | the names of the sections made and not left, oldest first |
| `RESTRICTIONS` | the three values `restrict` takes |
| `SECTION_PREFIX` | what every section's name starts with |

## Options of `section`

`{ selector, restrict, defaultElement, id, onCancel, onConfirm }`. See [the guide](Joining-the-game's-navigation#options).

## The handle

`{ name, focus(target), refresh(), leave(), held() }`.

## A section's name

`aceuiapploader.<owner>`, or `aceuiapploader.<owner>.<id>` with the `id` option. `owner` is the app's name.

A section made again under the same name replaces the one before.

## What it adds to every page

One listener for the game's menu actions and two on the window, when the library loads. They do nothing until an app makes a section.

## See also

- [How the game's navigation works](How-the-game's-navigation-works)
- [The library at a glance](The-library-at-a-glance)

<!-- written by tools/publish_wiki.py from docs/: change it there, not here -->
