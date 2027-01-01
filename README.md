# Realistic T-Rex Add-on (Minecraft Bedrock Edition)

A Minecraft Bedrock add-on that adds a realistic Tyrannosaurus rex mob to your worlds. The T-Rex comes with a fully custom 3D model, idle, walk and attack animations, hostile AI, spawn eggs, natural spawning, baby variants and a loot table — everything packaged as a behavior pack plus a resource pack.

## Install
1. Obtain the packed `.mcaddon` file (behavior pack "Realistic T-Rex BP" + resource pack "Realistic T-Rex RP").
2. Open the `.mcaddon` file on a device running Minecraft Bedrock Edition (Windows, Android, iOS, or console via a linked account). Minecraft imports both packs automatically.
3. Create or edit a world and enable **Realistic T-Rex BP** under Behavior Packs and **Realistic T-Rex RP** under Resource Packs.
4. Optional manual step: add your texture image at `Trex_RP/textures/entity/trex.png` (128x128, following the UV layout in `models/entity/trex.geo.json`), since PNG textures cannot be shipped as plain text files. Optionally add sound files (`sounds/trex/ambient.fsb`, `hurt.fsb`, `death.fsb`) and register them in `Trex_RP/sounds/sound_definitions.json`.

## Use
1. Summon the T-Rex with the command `/summon endredev:trex`, or use the green-brown spawn egg from the creative inventory.
2. T-Rexes spawn naturally and rarely on the surface in jungle biomes, in herds of 1-2, on any difficulty from easy upward.
3. Expect a dangerous predator: 150 health, 12 attack damage, full knockback resistance, and it hunts players, cows and sheep within range (villagers, pigs and chickens are also valid prey family targets).
4. About 10% of spawned T-Rexes are babies (100 health, 4 damage, smaller scale). Feed a baby raw beef or cooked beef to grow it up instantly.
5. Kill one to collect loot: bones, raw beef (cooked if killed by a player), leather, and a bonus diamond or emerald drop when killed by a player.

## Notes
- Manifest UUIDs are placeholders; generate unique UUIDs before distribution.
- Not intended for Marketplace publication; personal use only.
- In-game behavior, animations and spawning could not be verified inside a live game by the build tool.

---

More Minecraft Bedrock add-on projects by EnderDevelopment: https://github.com/EnderDevelopment

Project page: https://dash.enderdevelopment.com/community/99c9a465-b018-440f-80f9-b2a813c473ff?utm_source=github&utm_medium=readme&utm_campaign=auto_publish&utm_content=99c9a465-b018-440f-80f9-b2a813c473ff
