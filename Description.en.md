# ZanZarah Restoration · 0.9.6 Beta

[Русский](Description.ru.md) · [Download the patch](https://github.com/BeZJIuKiy/ZanZarah-Restoration/releases/latest/download/ZanZarah-Restore-Setup.exe) · [Report a bug](https://github.com/BeZJIuKiy/ZanZarah-Restoration/issues/new/choose) · [Controller layout](#controller-layout)

I made this unofficial patch for myself. I wanted to play ZanZarah again in widescreen, use a controller and spend less time looking at loading screens. I decided to share it with anyone else who’d like to revisit the game.

In **ZanZarah: The Hidden Portal** on Windows, you can now look inside the tavern from the street, walk in and talk to the bartender. The story, world and combat rules are unchanged.

**This is a beta, so you may run into bugs.** If you do, please [let me know](https://github.com/BeZJIuKiy/ZanZarah-Restoration/issues/new/choose) where you were and what you did just before it happened.

**The patch does not include any complete original game files. Installation requires the original Steam edition of ZanZarah: The Hidden Portal.**

Tested on Windows 11 with game version 1.010 ([Steam build 743506](https://store.steampowered.com/app/384570/)). You can continue from your existing saves.

## What’s new in 0.9.6

**Controller rumble in duels and exploration**

- Rumble builds as you charge a spell. Separate cues tell you when to release the button and when holding it longer risks hurting your fairy. Incoming hits feel different depending on your fairy’s resistance.
- Feel wild fairy attacks, item pickups, chests, pixie captures, whirlwind jumps and rune travel. A short pulse also tells you when you can use an item or a fairy ability nearby.
- Select the controller icon in Settings to switch individual cues on or off, adjust overall strength or disable rumble.
- If you miss faint cues, select the light or heavy motor threshold. Hold **A / ×** to test that motor and gradually raise the threshold until you feel it. “Default” leaves faint cues unchanged. The number in parentheses shows the test strength. Setting overall strength to 0% turns rumble off.
- The red damage flash now covers the full screen on widescreen displays.

Rumble is included in every installation. Tested on DualSense over Bluetooth with Steam Input. Motor sensitivity varies by controller.

Requires the original Steam version of ZanZarah 1.010 (build 743506). To upgrade from versions 0.9.0 through 0.9.5, close the game, run 0.9.6 over your existing installation and select the components you want to keep. Keep `_backup_original` for rollback.

## Changes in 0.9.5

Changes to **Fast transitions between locations**

- In Tiralin’s dungeon, a stone wall no longer hides the stairway. Gaps along the sides and under the arch have been closed.
- In the lava caves, turning back in the tunnel could cause Amy to fall through the floor. This has been fixed, and the camera no longer cuts through Amy at the crossing.
- The colored lights on the lift keys are visible from a distance on the way back through the tunnel.
- From the tavern in the elf village, you can now see the lock on Rufus’s door while the house is locked by the story.

## Changes in 0.9.4

This update fixes two areas in **Fast transitions between locations**.

- In the Enchanted Forest near the broken arch, the green strip behind the trees is gone and the clouds fade into the distance. The cliffs on the path to the Ruins no longer show gaps or a dark seam.
- In Monagham’s dwarf factory, the gap in the right wall is closed and the floor at the doorway now lines up with the walkway outside. When you turn around after leaving, a black surface no longer blocks the view into the workshop.

## Changes in 0.9.3

When you leave the first house in Monagham, the cavern backdrop now stays aligned with the view through the doorway. The black wedge on the left lantern’s crystal is gone. This fix is part of **Fast transitions between locations**.

## Changes in 0.9.2

- A trainer’s fairy keeps its position as you cross an open doorway and return. You can see this when backing out of a room in the dwarf tower. Previews load fewer animations. Short pauses can still occur at area boundaries.
- Fixed gaps, fog and foliage in several passages. In the Cloud Realm, the next island is visible through the open vortex. The camera in the opening sequence has also been corrected.
- During free exploration, **L1 + R1 overwrites the current save slot**. In duels, press R2 or Circle to jump. Controller fixes cover dialogue choices, rewards and the chest puzzle. The widescreen catch prompt now points to the correct item.

## Faster travel between areas

As Amy approaches a door, gate or tunnel, the game starts preparing the next area. An open passage can reveal the street, room or path beyond it. When the next scene is ready, you can walk through without a fade or loading screen.

- Fast transitions work in both directions at **88 of 108 passages**. The other 20 retain normal loading. Long-distance teleports work as before.
- Doors, gates and thresholds fit their openings more closely. Fixes address gaps, lighting changes and camera jumps at specific entrances. Plants and a bench remain visible through the arch in Tiralin even while the game prepares the nearby house.
- The game spreads model creation across frames and keeps models available for longer when you turn back. If the next area is still loading, the game falls back to the original transition.

## Widescreen and HD textures

The camera preserves the vertical field of view and shows more of the world on either side. Tested at 16:9 and 2560×1080. Health, mana and spell slots stay near the centre during battles. Fixes keep the bottom row of the battle interface on screen and clear stale frames from the edges of the main menu.

The optional HD pack covers **2,518 textures** processed with Real-ESRGAN. Character, fairy, item and plant textures have four times their original width and height. Environment textures and distant backgrounds have twice their original dimensions. The pack preserves transparent foliage and soft glow edges.

You can enable HD textures and fast transitions independently. Widescreen support is included in every configuration.

## Controller layout

I tested the controls on DualSense. Xbox labels show the equivalent buttons. × is the PlayStation Cross button. Arrows refer to the D-pad unless a stick is specified. You can still use the keyboard and mouse.

**During free exploration, pressing L1 + R1 (LB + RB) together overwrites your current save slot.**

### Exploration

| PlayStation | Xbox | Action |
| --- | --- | --- |
| Left stick | Left stick | Move |
| Right stick | Right stick | Look around |
| × | A | Interact when prompted, for example to talk to a character |
| R2 | RT | Primary action |
| ○ | B | Jump |
| △ | Y | Open or close the bag once it’s available |
| Options | Menu | Open the pause menu and journal |
| L1 + R1 | LB + RB | Quicksave to the current slot |

### Menus, settings and help

| PlayStation | Xbox | Action |
| --- | --- | --- |
| D-pad | D-pad | Move the highlight |
| Left stick | Left stick | Move the cursor |
| × | A | Confirm |
| ○ | B | Cancel or go back |
| L1 / R1 | LB / RB | Switch settings tabs |
| Create / Share | View | Open help (F1) |
| ← / → | ← / → | Turn help pages. Press ○ (B) to close |

### Intro, dialogue and chest puzzle

| PlayStation | Xbox | Action |
| --- | --- | --- |
| × or ○ | A or B | Skip the intro video |
| ↑ / ↓ | ↑ / ↓ | Highlight a reply |
| × | A | Advance, reply or collect a reward. Release and press again for the next action |
| D-pad | D-pad | Highlight a tile in the chest puzzle |
| × | A | Select the tile |

### Bag, runes and fairy collection

| PlayStation | Xbox | Action |
| --- | --- | --- |
| L1 / R1 | LB / RB | Switch bag tabs |
| L2 / R2 | LT / RT | Scroll the list |
| D-pad or left stick | D-pad or left stick | Highlight an item or target |
| × | A | Pick up an item, fairy or spell. Move to the target and press again to place or use it |
| ○ | B | Cancel the selection or go back |
| ← / → | ← / → | Move between rune columns |
| D-pad | D-pad | Browse the fairy collection |

### Shop

| PlayStation | Xbox | Action |
| --- | --- | --- |
| ↑ | ↑ | Move from Buy to the quantity arrows |
| ← / → | ← / → | Choose minus or plus |
| × | A | On an arrow, change the quantity by one |
| L1 / R1 | LB / RB | Subtract or add 10. Hold to repeat |
| ↓ | ↓ | Return to Buy |
| × | A | On Buy, confirm the purchase |

You can buy up to 999 items at a time if you have enough currency and space in your bag. If the merchant asks for crystals, elven coins don’t count. On a keyboard, type the quantity or use the + and − keys.

### Before a duel

| PlayStation | Xbox | Action |
| --- | --- | --- |
| ↑ or ← | ↑ or ← | Previous fairy |
| ↓ or → | ↓ or → | Next fairy |
| Right stick ← / → | Right stick ← / → | Rotate the camera |
| × | A | Start the duel |

### During a duel

| PlayStation | Xbox | Action |
| --- | --- | --- |
| Left stick | Left stick | Move |
| Right stick | Right stick | Aim |
| R1 | RB | Hold to charge an attack, release to fire |
| L1 | LB | Switch spells |
| ↑ / ↓ | ↑ / ↓ | Select a fairy that can fight. The switch takes effect about a second after the last press |
| R2 or ○ | RT or B | Jump |

## Startup and settings

- Holding a button while leaving a menu no longer triggers an unintended action. Control also returns after the opponent’s final line of dialogue.
- When you launch the game from Steam, the Command Prompt closes as soon as the game takes focus. It may appear briefly during startup.
- Fixed a black screen when launching from the Steam library that previously required switching away from the game and back.
- Adjust resolution, view distance, small object visibility and sound in the game. Hold **Shift** during startup to open the original settings dialog.
- The game runs in a borderless fullscreen window. Fixes improve mouse capture after **Alt+Tab** and menu navigation with **Esc**. The game can use more address space on 64-bit Windows.

## Install, update or remove

1. Close the game. Back up your `Save` folder as a precaution. Allow about 8 GB of free space, or about 4 GB on each drive if the game and Windows temporary folder are on different drives.
2. Download **ZanZarah-Restore-Setup.exe** from the Assets section of the [latest release](https://github.com/BeZJIuKiy/ZanZarah-Restoration/releases/latest).
3. Run the installer, check the game’s root folder, choose the components and click **Install**. Both options are enabled by default. Launch the game through Steam as usual.
4. To update, run the new installer and select the components you want to keep. To remove the patch, close the game and click **Uninstall patch**. Keep the `_backup_original` folder until you uninstall.

The installer uses original game files. If another mod has changed a required file, back it up and restore the original first. The installer supports English and Russian. It preserves the game’s existing language, voices and movies. Translations are available separately.

## Known limitations

Brief pauses can still occur on the first approach or after an area has been fully unloaded. Some scenery may appear late through certain openings. Higher draw distances can affect performance.

Please [report issues](https://github.com/BeZJIuKiy/ZanZarah-Restoration/issues/new/choose) with the patch version, selected components and steps to reproduce. For transitions, include the direction of travel, a nearby landmark and a screenshot if possible.

This is an independent fan project. The game belongs to its respective rights holders. The patch uses [dgVoodoo2 2.87.6 by Dege](https://github.com/dege-diosg/dgVoodoo2/releases/tag/2.87.6) and [SDL 3](https://github.com/libsdl-org/SDL). Textures were processed with [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN).
