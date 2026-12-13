# ZanZarah Restoration · 0.9.2 Beta

[Русский](Description.ru.md) · [Download the patch](https://github.com/BeZJIuKiy/ZanZarah-Restoration/releases/download/v0.9.2/ZanZarah-Restore-Setup.exe) · [Report a bug](https://github.com/BeZJIuKiy/ZanZarah-Restoration/issues/new/choose)

An unofficial Windows patch for **ZanZarah: The Hidden Portal**. It keeps the original world, story and combat system. Look through an open doorway into the next area, see more of the world on a widescreen display and use a controller to explore, talk, trade and fight.

**The patch does not include any complete original game files. Installation requires the original Steam edition of ZanZarah: The Hidden Portal.**

Tested on Windows 11 with game version 1.010 ([Steam build 743506](https://store.steampowered.com/app/384570/)). You can continue from your existing saves.

## What’s new in 0.9.2

- A trainer’s fairy keeps its position as you cross an open doorway and return. You can see this when backing out of a room in the dwarf tower. Previews load fewer animations. Short pauses can still occur at area boundaries.
- Fixed gaps, fog and foliage in several passages. In the Cloud Realm, the next island is visible through the open vortex. The camera in the opening sequence has also been corrected.
- During free exploration, **L1 + R1 overwrites the current save slot**. In duels, press R2 or Circle to jump. Controller fixes cover dialogue choices, rewards and the chest puzzle. The widescreen catch prompt now points to the correct item.

Requires the original Steam version of ZanZarah 1.010 (build 743506). To upgrade from 0.9.0 or 0.9.1, close the game, run 0.9.2 over your existing installation and select the components you want to keep. Keep `_backup_original` for rollback.

## Faster travel between areas

As Amy approaches a door, gate or tunnel, the game starts preparing the next area. An open passage can reveal the street, room or path beyond it. When the next scene is ready, you can walk through without a fade or loading screen.

- Fast transitions work in both directions at **88 of 108 passages**. The other 20 retain normal loading. Long-distance teleports work as before.
- Doors, gates and thresholds fit their openings more closely. Fixes address gaps, lighting changes and camera jumps at specific entrances. Plants and a bench remain visible through the arch in Tiralin even while the game prepares the nearby house.
- The game spreads model creation across frames and keeps models available for longer when you turn back. If the next area is still loading, the game falls back to the original transition.

## Widescreen and HD textures

The camera preserves the vertical field of view and shows more of the world on either side. Tested at 16:9 and 2560×1080. Health, mana and spell slots stay near the centre during battles. Fixes keep the bottom row of the battle interface on screen and clear stale frames from the edges of the main menu.

The optional HD pack covers **2,518 textures** processed with Real-ESRGAN. Character, fairy, item and plant textures have four times their original width and height. Environment textures and distant backgrounds have twice their original dimensions. The pack preserves transparent foliage and soft glow edges.

You can enable HD textures and fast transitions independently. Widescreen support is included in every configuration.

## Controller support and shopping

Use a controller for exploration, dialogue, menus, inventory, maps, runes, fairy selection and combat. Tested with DualSense. Keyboard and mouse remain available.

- **Create / Share** on PlayStation controllers and **View** on Xbox controllers open F1 help. You can browse the pages with the controller.
- Buy up to 999 items at once. Type the quantity or adjust it in steps of 1 or 10 with a controller. The shop checks available space and the currency required for each offer.
- Holding a button while leaving a menu no longer triggers an unintended action. Control also returns after the opponent’s final line of dialogue.

## Startup and settings

- When you launch the game from Steam, the Command Prompt closes as soon as the game takes focus. It may appear briefly during startup.
- Fixed a black screen when launching from the Steam library that previously required switching away from the game and back.
- Adjust resolution, view distance, small object visibility and sound in the game. Hold **Shift** during startup to open the original settings dialog.
- The game runs in a borderless fullscreen window. Fixes improve mouse capture after **Alt+Tab** and menu navigation with **Esc**. The game can use more address space on 64-bit Windows.

## Install, update or remove

1. Close the game. Back up your `Save` folder as a precaution. Allow about 8 GB of free space, or about 4 GB on each drive if the game and Windows temporary folder are on different drives.
2. Download **ZanZarah-Restore-Setup.exe** from the Assets section of the [0.9.2 Beta release](https://github.com/BeZJIuKiy/ZanZarah-Restoration/releases/tag/v0.9.2).
3. Run the installer, check the game’s root folder, choose the components and click **Install**. Both options are enabled by default. Launch the game through Steam as usual.
4. To update, run the new installer and select the components you want to keep. To remove the patch, close the game and click **Uninstall patch**. Keep the `_backup_original` folder until you uninstall.

The installer uses original game files. If another mod has changed a required file, back it up and restore the original first. The installer supports English and Russian. It preserves the game’s existing language, voices and movies. Translations are available separately.

## Known limitations

Brief pauses can still occur on the first approach or after an area has been fully unloaded. Some scenery may appear late through certain openings. Higher draw distances can affect performance.

Please [report issues](https://github.com/BeZJIuKiy/ZanZarah-Restoration/issues/new/choose) with the patch version, selected components and steps to reproduce. For transitions, include the direction of travel, a nearby landmark and a screenshot if possible.

This is an independent fan project. The game belongs to its respective rights holders. The patch uses [dgVoodoo2 2.87.6 by Dege](https://github.com/dege-diosg/dgVoodoo2/releases/tag/2.87.6) and [SDL 3](https://github.com/libsdl-org/SDL). Textures were processed with [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN).
