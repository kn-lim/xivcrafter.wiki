# XIVCrafter

XIVCrafter is a CLI application written in Go that automatically activates multiple crafting macros while refreshing food and potion buffs.

<p align="center">
  <img src="https://raw.githubusercontent.com/kn-lim/kn-lim/main/xivcrafter/xivcrafter_ui.gif"></img>
</p>

_Use this tool at your own risk._

For a detailed guide on using XIVCrafter, go to the [User Guide](https://github.com/kn-lim/xivcrafter/wiki/User-Guide).

## About

XIVCrafter uses a JSON file to hold information on hotkeys and crafting recipes. Once you get XIVCrafter to the crafting section of the app, it will create a global keyboard hook, so that when the user presses the **Start/Pause** hotkey, XIVCrafter will detect that keypress and start the crafting process.

When launching XIVCrafter for the first time, it will prompt you to fill out the settings.

This was made to help automate a tedious task and to learn Go. If there's any improvements I can make to the code, please tell me by submitting an [Issue](https://github.com/kn-lim/xivcrafter/issues) about it. Thanks!

***

If you want to use the CLI version that doesn't use [bubbletea](https://github.com/charmbracelet/bubbletea), please use [v0.2.1](https://github.com/kn-lim/xivcrafter/tree/v0.2.1) or [download it here](https://github.com/kn-lim/xivcrafter/releases/tag/v0.2.1). _DEPRECATED_