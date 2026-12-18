# Changelog

All notable changes to Anvil Cost Calculator are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Anvil Cost Calculator is versioned semantically (`MAJOR.MINOR.PATCH`).
It runs on Minecraft 26.4 (Fabric only for now), 26.3, 26.2 and 26.1 (Fabric + Forge + NeoForge, Java 25) and requires
[Mycel](https://github.com/MyCelium-GG/MyCel-Lib) (`my.celium.org`).

## [1.4.4] - 2026-12-18

### Changed
- NeoForge and Forge: also for Minecraft 26.4.1.
- Requires Mycel 1.9.2 or newer.

### Fixed
- Forge 26.4: no more crash at startup on Forge 26.4-67.0.6 and newer, which includes Forge for 26.4.1 (Forge removed the call the mod used to add its settings screen).

## [1.4.3] - 2026-12-17

### Changed
- Fabric: also for Minecraft 26.4.1 (the 26.4 jar runs on it unchanged).
- Requires Mycel 1.9.1 or newer.

## [1.4.2] - 2026-12-11

### Added
- Forge support on Minecraft 26.4.

### Changed
- Requires Mycel 1.8.2 or newer.

## [1.4.1] - 2026-12-09

### Added
- NeoForge support on Minecraft 26.4.

### Changed
- Requires Mycel 1.8.1 or newer.

## [1.4.0] - 2026-12-08

### Added
- Minecraft 26.4 support on Fabric. Forge and NeoForge follow as soon as they support 26.4.

### Changed
- Requires Mycel 1.8.0 or newer.

## [1.3.0] - 2026-11-19

### Added
- In 11 languages: English, German, Spanish, French, Dutch, Brazilian Portuguese, Russian, Polish, Italian, Japanese and Simplified Chinese.
- Installed without Mycel, the game still starts: the mod stays off and tells you in chat that Mycel is missing, with a download link.

### Changed
- Needs Mycel 1.7.0.
- The planner is redone as a normal Minecraft menu: a centred title, dark lists and vanilla buttons. Each enchantment has an "On item" and a "Book" button: click for the next level, right-click for the previous one, shift-click for max or off.
- The cheapest order shows each anvil step with the real item and book icons (left slot + right slot) and its cost in the anvil's own green, or red when it is Too Expensive.

## [1.2.2] - 2026-11-04

### Changed
- Built for Mycel 1.6.1: chat messages get the new MyCelium look, and Mycel can share anonymous stats if you agree. What is sent: https://wiki.mycelium-gg.org/privacy#mycel-stats

### Added
- Anonymous stats (which items and enchantments get planned, how expensive plans are) so we know what to improve. They follow your answer on Mycel's stats screen; nothing else is asked. What is sent: https://wiki.mycelium-gg.org/privacy#stats-anvilcostcalculator

## [1.2.1] - 2026-11-02

### Added
- `noLevelLimit` setting (off by default): removes Too Expensive, so anvil steps can cost 40 levels or more. The planner then stops avoiding those steps. Works in singleplayer and on servers that have the mod.

### Fixed
- The `debug` setting was on by default in new configs and filled the game log; it is off now.

### Changed
- Settings screen: on/off settings now show their real state when it opens (fixed in Mycel).
- Built against the newest Fabric API, Forge and NeoForge, including the first stable NeoForge for 26.3.

## [1.1.0] - 2026-10-28

### Added

- Minecraft 26.2 and 26.1 (26.1, 26.1.1, 26.1.2) support. Each release now
  has jars for 26.3, 26.2 and 26.1 on Fabric, Forge and NeoForge; pick the
  ones named for your Minecraft.

### Changed

- Requires Mycel 1.5.1 (for the same Minecraft version).

## [1.0.4] - 2026-10-26

### Changed

- Requires Mycel 1.4.1.

### Fixed

- NeoForge no longer stops at a warning screen during start-up because of
  this mod's icon setting.

## [1.0.3] - 2026-10-25

### Changed

- Requires Mycel 1.4.0. Operators now get one chat line per session when a
  MyCelium mod has an update, and `/mycel mods` marks it.

## [1.0.2] - 2026-10-23

### Changed

- Requires Mycel 1.3.1. The planner and the tooltip line use Mycel's shared
  wiki theme instead of private copies of the same colors.

## [1.0.1] - 2026-10-19

### Changed

- Updated Mycel lib to 1.3.0: Mycel's chat messages now use the MyCelium wiki's
  red style.
- Checks for new versions through the MyCelium wiki (one log line when an
  update is out; turn off with `enableUpdateChecker` in `config/mycel.json`).

## [1.0.0] - 2026-10-18

### Added

- Initial release.
- **XP** button on the anvil opens a planner (the anvil stays open):
  pick any enchantable item - every tool, weapon, armor piece and oddity
  like flint and steel or elytra - or an Enchanted Book to combine books
  only; set the enchantments it already has, the books to add and its prior
  anvil uses; get the cheapest combine order with per-step and total level
  costs, your level and the total in XP points.
- Pre-filled from the anvil's left slot; conflicting enchantments locked;
  last setup remembered for the session.
- Vanilla-exact cost formula (prior work, halved book fees, level merging,
  conflict penalty). Exhaustive search for up to 8 books, balanced pairing
  beyond; survival plans avoid 40+ level steps when possible.
- Tooltip line on anvil-used items: anvil uses and prior work penalty.
- Config (`config/anvilcostcalculator.json`): `enabled`, `showButton`,
  `showTooltip`, `showXpPoints`. Reload live with
  `/mycel reload anvilcostcalculator`; config screen available from the mod
  list on Forge and NeoForge.
- Client-side only, no keybinds. Built on Mycel 1.2.1
  (`com.github.MyCelium-GG:MyCel-Lib:1.2.1` via JitPack).
