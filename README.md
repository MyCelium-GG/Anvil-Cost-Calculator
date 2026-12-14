![Anvil Cost Calculator](docs/img/page/title.png)

<p align="center">
  <a href="https://www.curseforge.com/minecraft/mc-mods/anvil-cost-calculator"><img src="https://img.shields.io/curseforge/dt/1752296?style=flat-square&logo=curseforge&logoColor=white&label=downloads&color=F16436" alt="CurseForge downloads"></a>
  <a href="https://www.curseforge.com/minecraft/mc-mods/anvil-cost-calculator/files"><img src="https://img.shields.io/badge/Minecraft-26.1%20--%2026.4-62B47A?style=flat-square" alt="Minecraft 26.1 to 26.4"></a>
  <img src="https://img.shields.io/badge/loaders-Fabric%2C%20Forge%2C%20NeoForge-1E88E5?style=flat-square" alt="Fabric, Forge, NeoForge">
  <img src="https://img.shields.io/badge/side-client%20only-8E44AD?style=flat-square" alt="Client only">
  <img src="https://img.shields.io/badge/Java-25-E76F00?style=flat-square&logo=openjdk&logoColor=white" alt="Java 25">
  <a href="https://www.curseforge.com/minecraft/mc-mods/mycel"><img src="https://img.shields.io/badge/requires-Mycel-F16436?style=flat-square&logo=curseforge&logoColor=white" alt="Requires Mycel"></a>
  <a href="https://wiki.mycelium-gg.org/anvilcostcalculator/"><img src="https://img.shields.io/badge/docs-wiki-0A7BBB?style=flat-square" alt="Docs on the wiki"></a>
  <a href="https://github.com/MyCelium-GG/Anvil-Cost-Calculator/blob/main/LICENSE"><img src="https://img.shields.io/github/license/MyCelium-GG/Anvil-Cost-Calculator?style=flat-square&color=F2C14E" alt="License"></a>
</p>

<p align="center">
  <a href="https://wiki.mycelium-gg.org/anvilcostcalculator/"><img src="docs/img/page/b-wiki.png" alt="Wiki" height="45"></a>
  <a href="https://www.curseforge.com/minecraft/mc-mods/mycel"><img src="docs/img/page/b-mycel.png" alt="Get Mycel" height="45"></a>
</p>

![The planner showing the cheapest order for a diamond chestplate, with the level cost of each step](docs/img/page/planner-chestplate.png)

![What it does](docs/img/page/h-what-it-does.png)

The order in which you combine books on an anvil changes the price a lot. The wrong order costs you dozens of levels, or ends in "Too Expensive!" and a ruined plan. This mod works out the cheapest order before you spend anything.

![How to use it](docs/img/page/h-how-to-use-it.png)

Click the XP button on the anvil screen. There's no key to learn.

Pick the item you want to enchant, set what it already has, and choose the books to add. If an item is already in the left slot of the anvil, it's filled in for you, and enchantments that don't go together are locked.

You get a list of steps: what goes in the left slot, what goes in the right slot, and how many levels each step costs.

![The XP button on the anvil screen](docs/img/page/anvil-button.png)

![Exact prices](docs/img/page/h-exact-prices.png)

The calculator uses the same math as the game, including the penalty that grows every time an item has been on an anvil, the discount for books, and merging two levels into one. If there's any order that avoids "Too Expensive!", it finds it.

It works for tools, weapons, armor, elytra, flint and steel, and for combining books with each other.

![Know what you hold](docs/img/page/h-know-what-you-hold.png)

Item tooltips show how often something has been on an anvil and how much extra that costs. You can see at a glance whether a sword is still worth upgrading.

![An item tooltip with its anvil uses and the prior work penalty](docs/img/page/tooltip.png)

![How to install](docs/img/page/h-how-to-install.png)

Put Anvil Cost Calculator and Mycel, the small library all our mods use, into your mods folder. On Fabric you also need Fabric API. It runs only in your own game, so it works on every server.

- **Minecraft**: 26.1 to 26.4
- **Loaders**: Fabric, Forge and NeoForge
- **Java**: 25
- **Languages**: English, German, Spanish, French, Dutch, Brazilian Portuguese, Russian, Polish, Italian, Japanese, Simplified Chinese

![Settings](docs/img/page/h-settings.png)

The settings are in `config/anvilcostcalculator.json`. You can also change them in game: from the mod list, on Fabric with Mod Menu, or with `/mycel set anvilcostcalculator`.

| Key | Default | What it does |
| --- | --- | --- |
| `enabled` | `true` | Master switch. Set it to `false` and the button and tooltip line disappear until you flip it back. |
| `showButton` | `true` | Show the XP planner button on anvil screens. The button is added when the anvil opens, so a change shows up the next time you open one. |
| `showTooltip` | `true` | Add the Anvil uses · Prior work line to tooltips of items that have been through an anvil. |
| `showXpPoints` | `true` | Under the plan's total, also show roughly how many XP points it costs from your current level. |
| `noLevelLimit` | `false` | Remove Too Expensive: anvil steps may cost 40 levels or more, and the planner stops avoiding them. You still pay the levels. Works in singleplayer and on servers that have the mod; on a server without it, the anvil still says Too Expensive. |
| `debug` | `false` | Write the planner's clicks and every calculated plan to the game log (lines tagged `[debug]`). Handy when reporting a problem; leave it off otherwise. |

![Anonymous stats](docs/img/page/h-anonymous-stats.png)

Anvil Cost Calculator can send anonymous stats and errors in its own code. In your own game a screen asks you first, and nothing is sent before you agree. On servers it is on unless the owner sets `shareStats` and `shareErrors` to `false` in `config/mycel.json`. Nothing is sent on the very first start. [What is sent](https://wiki.mycelium-gg.org/privacy#stats-anvilcostcalculator)

Every detail is on the wiki.

<p align="center">
  <a href="https://wiki.mycelium-gg.org/anvilcostcalculator/"><img src="docs/img/page/b-wiki.png" alt="Wiki" height="45"></a>
  <a href="https://www.curseforge.com/minecraft/mc-mods/mycel"><img src="docs/img/page/b-mycel.png" alt="Get Mycel" height="45"></a>
</p>

![More from MyCelium](docs/img/page/h-more-from-mycelium.png)

<p align="center">
  <a href="https://www.curseforge.com/minecraft/mc-mods/brewing-plus"><img src="docs/img/page/b-brewing.png" alt="Brewing+" height="45"></a>
  <a href="https://www.curseforge.com/minecraft/mc-mods/better-librarians"><img src="docs/img/page/b-better-librarians.png" alt="Better Librarians" height="45"></a>
  <a href="https://www.curseforge.com/minecraft/mc-mods/instant-xp-pickup"><img src="docs/img/page/b-instantxp.png" alt="InstantXP" height="45"></a>
</p>
