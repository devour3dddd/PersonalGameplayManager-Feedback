# Changelog

## 2.5.7 — Titan & Combat Update

- Fixed Titan's Mind Throw unlock and recovery on older saves, including free recovery for eligible full-set owners after defeating Hermit.
- Fixed harpoon mechanics and Titan set permit redemption; repeated redemption does not consume another permit or grant duplicate magic.
- Added **Hide PGM buttons** in Eclipse mod settings; buttons can be restored without restarting.
- Fixed stale redemption messages in Titan and Underworld Arsenal menus.
- Optimized UI code and fixed Lua errors.
- Updated compatibility with Eclipse 1.2.5.

The requested ×30 enemy health multiplier was investigated but is not reliably supported by the current Eclipse API for existing campaign enemies.

Two editions are available: DE128 (requires DE128 0.90.x) and Core (without DE128). Install only one. Existing settings and save compatibility are preserved. Tested on Eclipse 1.2.5 on PC.

## 2.5.6 — Economy Fix

- Fixed missing upgrade buttons for enchanted equipment when PGM discounts are enabled.
- Separated purchase and upgrade discounts, with a shared price setting of 1%, 50%, or 100% of the original cost.
- Preserved the game's original payment currencies instead of removing gem payment options.
- Preserved existing settings, profiles and save compatibility.
- Reopen the shop after changing discount settings.
- Winter Modern, Classic, 19 relics and 22 synergies remain available.

Tested on Eclipse 1.2.3 on PC. Android performance and reported third-party mod conflicts remain unverified.

## 2.5.5 — Winter Modern

### Interface
- Redesigned seasonal interface with animated snowfall, icy decorations, glass panels, modern typography and updated controls.
- Optional winter theme; switch back to Classic in Eclipse Mod settings and reopen PGM.
- Updated in-game What's New page and seasonal branding.

### Titan Set
- Restored sword and Mind Throw icons; armor, helmet and harpoon use native silhouettes.
- Restored native harpoon mechanics and four-second cooldown.
- Preserved existing item IDs and removed artificial pulling.
- Mind Throw is automatically granted to eligible Titan Set owners after defeating Hermit, including existing campaigns, without requiring DE128.
- Existing supported spells are checked before granting; a later independent reward from another mod may still produce a duplicate.

### Resources
- Lossless PNG optimization, deduplication and removal of unused assets.
- On-demand loading of localized text images and cleaner packaging.
- All 19 relics and 22 synergies retained; no new relics or synergies in this update.

Tested on Project Eclipse 1.2.3. Back up saves before updating.

## 2.5.0 — Relic Ascension

- Expanded the roster to 19 relics in four rarity tiers.
- Added 17 pair synergies and five triple synergies with live previews and a catalog.
- Added a customizable training arena, three saved builds and relic analytics.
- Added free rerolls, activation notifications and audio cues.
- Expanded the Combat Journal and updated equipment compatibility.
