The loader comes with three tools for people who write apps. They are in the loader's own file, so there is nothing to install.

| Tool | What it is for | Opens with |
| --- | --- | --- |
| [The Dev Console](The-Dev-Console) | reading the log in the game, and running JavaScript against the live page | the key left of 1 |
| [The UI Profiler](The-UI-Profiler) | finding what an app costs each frame, beside the game's own HUD | F11 |
| [The Capabilities Probe](The-Capabilities-Probe) | finding out what JavaScript can do inside the game's engine | its switch |

## Switching them on

They are hidden until asked for.

1. In the car, open the app drawer at the right edge of the screen.
2. At its foot, switch on **DEVELOPER APPS**.
3. Switch on the tool you want, like any app.

In the menus the same switches are on **Settings > Gameplay > UI APPS**, under DEVELOPER APPS.

## Good to know

- **They run in the car.** The Capabilities Probe also listens on the menu pages, where it draws nothing. From loader 0.31.0 (not released yet), the Dev Console is on the menus too.
- **Each key can be changed** in the tool's options, from its row in the drawer.
- **They cost nothing while switched off**, and the Profiler records nothing until asked.
- **Other apps can use them from code** while they run: `ACEUIAppLoader.shared.get("profiler")`, `"devconsole"`, `"capabilities"`.

## See also

- [Your first app](Your-first-app)
- [Naming work for the profiler](Naming-work-for-the-profiler)

<!-- written by tools/publish_wiki.py from docs/: change it there, not here -->
