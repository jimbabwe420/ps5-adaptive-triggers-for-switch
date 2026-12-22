# PS5 Adaptive Triggers for Switch

Makes the adaptive triggers on a PS5 DualSense controller work on a modded Nintendo Switch, with different effects for different games.

This is an unofficial version of [MissionControl](https://github.com/ndeadly/MissionControl) 0.16.2 with trigger effects added. It includes all of MissionControl, so you don't need to install that separately.

## Features

- **Per-game effects.** More than 5,500 title IDs are compatible, and are sorted to the best matching presets, such as a gun click in shooters, a stiff brake in racing games and bow tension in Zelda. Every other game gets a soft, light push.
- **Rumble shake.** In most presets, the trigger you're holding shakes along with the game's rumble.
- **Trigger Settings app.** Swap presets for your installed games, edit them, or make your own.
- **Live preview.** Switch presets or change a setting and feel it on your controller right away.
- **Eight effect types.** Off, resistance, slope, gun click, bow, recoil, gallop and engine.

<img width="1280" height="720" alt="2026122202231000-F6CF2A0BEFD23C20567BAC858C1C0B0B" src="https://github.com/user-attachments/assets/13d661d7-9b29-4514-a811-05eca1addb5a" />
<img width="1280" height="720" alt="2026122202231400-F6CF2A0BEFD23C20567BAC858C1C0B0B" src="https://github.com/user-attachments/assets/451314df-43c9-4314-a63b-cd576c71e5cb" />
<img width="1280" height="720" alt="2026122202234000-F6CF2A0BEFD23C20567BAC858C1C0B0B" src="https://github.com/user-attachments/assets/e188c874-b75c-4e4f-a216-82b511d05757" />
<img width="1280" height="720" alt="2026122202231700-F6CF2A0BEFD23C20567BAC858C1C0B0B" src="https://github.com/user-attachments/assets/5751d605-3a8f-4c03-bf8f-0cda83e72b71" />

## What you need

- A modded Nintendo Switch, Switch Lite or Switch OLED running [Atmosphère](https://github.com/Atmosphere-NX/Atmosphere). It does not work on a Switch 2.
- **Atmosphère 1.12.2 or newer** if your firmware is 23.5.0 or newer. An older version can freeze the Switch at startup.
- A DualSense or DualSense Edge controller connected by **Bluetooth**. Cables and USB dongles won't work.

## Install

1. Turn the Switch fully off and put the SD card in your computer.
2. Copy the `atmosphere` and `config` folders from the card to your computer as a backup.
3. Download the zip from the [Releases](../../releases) page and unzip it.
4. Copy the `atmosphere`, `config` and `switch` folders to the main level of the SD card. **Merge** the folders and **replace** any files.
   - **Mac:** hold Option while dragging and choose Merge. Replace deletes your other mods.
5. Put the card back and start Atmosphère the way you normally do.

## Connect your controller

1. On the Switch, open **Controllers > Change Grip/Order**.
2. Hold **PS + Create** on the controller until the light blinks quickly.

Start a game, wait a couple of seconds and squeeze R2 slowly. The triggers feel normal on the home screen, because effects are only on while a game or the Trigger Settings app is open.

## Change the effects

Open the Homebrew Menu and choose **Trigger Settings**.

| Tab | What you can do |
|---|---|
| **Games** | See your installed games and change the preset each one uses |
| **Presets** | Edit a preset, make your own with **New**, and choose which games use it with **Add games** |
| **Settings** | Turn trigger effects or menu sounds on and off, or undo all your changes |

Editing a preset changes it for every game that uses it. Make a copy if you only want the change in one game.

You can also edit the effects by hand. The instructions are at the top of `config/MissionControl/triggers.ini`. Put your changes in a file called `triggers_user.ini` in the same folder so that updates don't erase them.

## Known limits

- Switch games don't send trigger data, so effects can't follow your weapon or ammo.
- Recoil keeps a steady beat while you hold the trigger. It doesn't match each shot.
- ZL and ZR are still on/off buttons in games. The triggers feel different, but don't become analog.
- The game list uses US title IDs. Some games from other regions may get the light default until you pick a preset for them.

## Troubleshooting

**I don't feel anything**
- Make sure the controller is connected by Bluetooth.
- Make sure a game is open, then wait a couple of seconds.
- Check that `triggers.ini` and `triggers_games.ini` are in `config/MissionControl` on the SD card.
- Restart the Switch.

**There's no shake when I shoot**
- Turn on vibration in the game and in the Switch's **System Settings > Controllers and Sensors**.

**My Switch won't start**
- Turn it off and delete `atmosphere/contents/010000000000bd00` from the SD card. Then copy that folder back from your backup if you had MissionControl before.

## Uninstall

1. Delete `atmosphere/contents/010000000000bd00` and `switch/TriggerSettings.nro` from the SD card.
2. To keep using PS5 controllers without the trigger effects, install the official [MissionControl](https://github.com/ndeadly/MissionControl/releases).

## Build it yourself

Fork this repository, turn on Actions, and run the workflow. It downloads MissionControl 0.16.2, applies `adaptive-triggers.patch` and puts the finished files under **Artifacts**.

## Credits

- [MissionControl](https://github.com/ndeadly/MissionControl) by ndeadly
- [dualsensectl](https://github.com/nowrep/dualsensectl) by nowrep, for the trigger effect format
- [titledb](https://github.com/blawar/titledb) by blawar, for the game list
- [stb](https://github.com/nothings/stb) by Sean Barrett, used in the settings app
- [M PLUS Rounded 1c](https://fonts.google.com/specimen/M+PLUS+Rounded+1c), the font in the settings app
- [libnx](https://github.com/switchbrew/libnx) and [switch-examples](https://github.com/switchbrew/switch-examples) by switchbrew
- Code written with help from Claude

Please report problems here, not to the MissionControl developer.

Not affiliated with Nintendo or Sony.

## License

GPL-2.0, the same as MissionControl. All source changes are in `adaptive-triggers.patch`.
