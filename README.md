# PSYCHRONIC_ATB-MZ

**RPG Maker MZ Plugin**

ATB Visual Bar v1.4 - Visual overlay for TPB battles with improved skill icons

## What It Does

PSYCHRONIC_ATB-MZ.js.

## Plugin File

- `PSYCHRONIC_ATB-MZ.js`
- Version: `1.4`
- Target: RPG Maker MZ
- Author: Psychronic
- URL: https://psychronic.itch.io

## Parameter Summary

- atbBarImage: The image file for the ATB bar (in img/system/).
- barX: X position of the ATB bar on the screen.
- barY: Y position of the ATB bar on the screen.
- iconStartX: X position where icons start (relative to bar).
- iconStartY: Y position where icons start (relative to bar).
- iconEndX: X position where icons finish (relative to bar).
- iconEndY: Y position where icons finish (relative to bar).
- actionIconX: X position where battler icon moves during their action.
- actionIconY: Y position where battler icon moves during their action.
- skillIconX: X position where skill/item icon is displayed during action.
- skillIconY: Y position where skill/item icon is displayed during action.
- skillNameX: X position where skill/item name is displayed during action.
- skillNameY: Y position where skill/item name is displayed during action.
- headOffsetY: Vertical offset (pixels) for the 32x32 head window in !$/$ enemy sprites.
- actorIconBackground: Background image for actor icons (in img/system/). Leave blank for none.
- enemyIconBackground: Background image for enemy icons (in img/system/). Leave blank for none.
- skipPartyMenu: If true, skips the party command menu (Fight/Escape) at battle start and proceeds to combat.
- hideBattleLog: If true, hides the battle log window during battles.
- showOnlyInTpb: Only show the ATB bar during Time Progress battles.
- showSkillIcons: Show skill/item icons during actions.
- showSkillNames: Show skill/item names during actions.
- skillNameFontSize: Font size for skill/item names.
- skillNameMaxWidth: Maximum width for skill/item names. Text will shrink to fit if too long.
- skillNameAlign: Text alignment for skill/item names.
- subjectHighlightColor1: Primary color for current subject highlight (R,G,B,Gray format).
- Additional parameters are documented in the plugin header/help text.

## Installation

1. Download `PSYCHRONIC_ATB-MZ.js`.
2. Place it in your RPG Maker MZ project's `js/plugins/` folder.
3. Enable it from the RPG Maker Plugin Manager.
4. Configure any plugin parameters or commands listed below.

## Full Plugin Help

PSYCHRONIC_ATB-MZ.js

Adds a visual ATB bar that shows battler turn progress.
Works with RPG Maker MZ's built-in "Time Progress (Wait)" battle system.

Set your battle system to "Time Progress (Wait)" in the database.
Use <atb icon: X> in actor or enemy notes to set a custom icon (X is the icon index from IconSet).

## Source

This standalone repository is generated from the latest PSYCHRONIC plugin source in the RPG Reactor Complex template.

## License

MIT. See `LICENSE`.
