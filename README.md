### I measure gaming catalogues instead of describing them.

I run three small sites that publish PC game trainers, Minecraft mods, shaders and texture packs —
about 1,200 pages. Every one of those pages claims which game version it works with. Almost none of
them are checked, so I started checking them against the publishers' own data.

**[pc-game-trainer-dataset](https://github.com/prometeusz99009/pc-game-trainer-dataset)** — 399 single-player PC
game trainers, 10,259 named cheat options, one row each.

| Measured | Result |
|---|---|
| Trainers matched to a Steam app id (exact name match) | **355 / 399** |
| Trainers last verified before their game's latest announcement | **325** |
| …with a patch, hotfix or version note since — median gap | **90 · 215 days** |
| Minecraft mod/shader/texture pages naming a version older than current release | **114 / 386** |

Every figure is produced by a script in the repo. No API keys — Steam's store search and
`ISteamNews` are public, and so is Mojang's version manifest.

**The audits:**
[freshness](https://prometeusz99009.github.io/pc-game-trainer-dataset/freshness.html) ·
[minecraft-versions](https://prometeusz99009.github.io/pc-game-trainer-dataset/minecraft-versions.html) ·
[what the trainers contain](https://prometeusz99009.github.io/pc-game-trainer-dataset/audit.html) ·
[all 399 as a table](https://prometeusz99009.github.io/pc-game-trainer-dataset/all-trainers.html)

**Data:** [CSV](https://raw.githubusercontent.com/prometeusz99009/pc-game-trainer-dataset/main/trainers.csv) ·
[JSON](https://raw.githubusercontent.com/prometeusz99009/pc-game-trainer-dataset/main/trainers.json) ·
[freshness.json](https://raw.githubusercontent.com/prometeusz99009/pc-game-trainer-dataset/main/freshness.json) (schema included) · MIT

