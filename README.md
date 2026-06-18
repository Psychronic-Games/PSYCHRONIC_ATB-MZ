# PSYCHRONIC_ATB-MZ

**RPG Maker MZ Plugin**

ATB Visual Bar v1.4 - Visual overlay for TPB battles with improved skill icons

## What It Does

Adds a visual ATB bar that shows battler turn progress. Works with RPG Maker MZ's built-in "Time Progress (Wait)" battle system.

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

Adds a visual ATB bar that shows battler turn progress.
Works with RPG Maker MZ's built-in "Time Progress (Wait)" battle system.

Set your battle system to "Time Progress (Wait)" in the database.
Use <atb icon: X> in actor or enemy notes to set a custom icon (X is the icon index from IconSet).

@param atbBarImage
@text ATB Bar Image
@type file
@dir img/system/
@default atb_bar
@desc The image file for the ATB bar (in img/system/).

@param barX
@text Bar X Position
@type number
@default 0
@desc X position of the ATB bar on the screen.

@param barY
@text Bar Y Position
@type number
@default 0
@desc Y position of the ATB bar on the screen.

@param iconStartX
@text Icon Start X
@type number
@default 32
@desc X position where icons start (relative to bar).

@param iconStartY
@text Icon Start Y
@type number
@default 16
@desc Y position where icons start (relative to bar).

@param iconEndX
@text Icon End X
@type number
@default 752
@desc X position where icons finish (relative to bar).

@param iconEndY
@text Icon End Y
@type number
@default 16
@desc Y position where icons finish (relative to bar).

@param actionIconX
@text Action Icon X
@type number
@default 400
@desc X position where battler icon moves during their action.

@param actionIconY
@text Action Icon Y
@type number
@default 16
@desc Y position where battler icon moves during their action.

@param skillIconX
@text Skill/Item Icon X
@type number
@default 400
@desc X position where skill/item icon is displayed during action.

@param skillIconY
@text Skill/Item Icon Y
@type number
@default 200
@desc Y position where skill/item icon is displayed during action.

@param skillNameX
@text Skill/Item Name X
@type number
@default 350
@desc X position where skill/item name is displayed during action.

@param skillNameY
@text Skill/Item Name Y
@type number
@default 250
@desc Y position where skill/item name is displayed during action.

@param headOffsetY
@text Head Offset Y
@type number
@default 8
@desc Vertical offset (pixels) for the 32x32 head window in !$/$ enemy sprites.

@param actorIconBackground
@text Actor Icon Background
@type file
@dir img/system/
@default
@desc Background image for actor icons (in img/system/). Leave blank for none.

@param enemyIconBackground
@text Enemy Icon Background
@type file
@dir img/system/
@default
@desc Background image for enemy icons (in img/system/). Leave blank for none.

@param skipPartyMenu
@text Skip Party Command Menu
@type boolean
@default false
@desc If true, skips the party command menu (Fight/Escape) at battle start and proceeds to combat.

@param hideBattleLog
@text Hide Battle Log
@type boolean
@default false
@desc If true, hides the battle log window during battles.

@param showOnlyInTpb
@text Show Only in TPB
@type boolean
@default true
@desc Only show the ATB bar during Time Progress battles.

@param showSkillIcons
@text Show Skill Icons
@type boolean
@default true
@desc Show skill/item icons during actions.

@param showSkillNames
@text Show Skill Names
@type boolean
@default true
@desc Show skill/item names during actions.

@param skillNameFontSize
@text Skill Name Font Size
@type number
@default 24
@desc Font size for skill/item names.

@param skillNameMaxWidth
@text Skill Name Max Width
@type number
@default 250
@desc Maximum width for skill/item names. Text will shrink to fit if too long.

@param skillNameAlign
@text Skill Name Alignment
@type select
@option left
@option center
@option right
@default left
@desc Text alignment for skill/item names.

@param subjectHighlightColor1
@text Subject Highlight Color 1
@type string
@default 100,100,100,0
@desc Primary color for current subject highlight (R,G,B,Gray format).

@param subjectHighlightColor2
@text Subject Highlight Color 2
@type string
@default 150,150,150,0
@desc Secondary color for current subject highlight pulse (R,G,B,Gray format).

@param targetHighlightColor1
@text Target Highlight Color 1
@type string
@default 0,100,200,0
@desc Primary color for selected target highlight (R,G,B,Gray format).

@param targetHighlightColor2
@text Target Highlight Color 2
@type string
@default 50,150,255,0
@desc Secondary color for selected target highlight pulse (R,G,B,Gray format).

@param pulseDuration
@text Pulse Duration
@type number
@default 60
@desc Duration of highlight pulse cycle in frames (60 = 1 second).

@param enableDebug
@text Enable Debug
@type boolean
@default false
@desc Enable console debug messages for troubleshooting.

## Source

This standalone repository is generated from the latest PSYCHRONIC plugin source in the RPG Reactor Complex template.

## License

MIT. See `LICENSE`.
