# XIVCrafter

XIVCrafter is a CLI application written in Go that automatically activates multiple crafting macros while refreshing food and potion buffs.

_Use this tool at your own risk._

For a detailed guide on using XIVCrafter, go to the [User Guide](https://github.com/kn-lim/xivcrafter/wiki/User-Guide).

## About

XIVCrafter uses a JSON file to hold information on hotkeys and crafting recipes. Once you get XIVCrafter to the crafting section of the app, it will create a global keyboard hook, so that when the user presses the **Start/Pause** hotkey, XIVCrafter will detect that keypress and start the crafting process.

This was made to help automate a tedious task and to learn Go. If there's any improvements I can make to the code, please submit an [Issue](https://github.com/kn-lim/xivcrafter/issues) about it.

## v0.3.0 Roadmap

- [x] Add UI using [bubbletea](https://github.com/charmbracelet/bubbletea)
- [x] Add crafter functionality and tie it to UI
- [x] Allow list of recipes to craft
- [x] Add and edit the list of recipes while running XIVCrafter
- [ ] Fix UI to ensure everything looks great

***

If you want to use the CLI version that doesn't use [bubbletea](https://github.com/charmbracelet/bubbletea), please use [v0.2.1](https://github.com/kn-lim/xivcrafter/tree/v0.2.1) or [download it here](https://github.com/kn-lim/xivcrafter/releases/tag/v0.2.1). _DEPRECATED_