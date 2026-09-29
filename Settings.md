# Settings

*Generated from the XenoNPCs source by `tools/xenonpcs/gen_wiki.py`: only settings the NPC code actually reads are listed.*

Server settings live in `config/xenonpcs-server.json`, written with every default the first time the server starts. Stop the server, change a value, start it again. XenoNPCs has no `/xenoset` command - that belongs to XenoPixels Network.

| Setting (JSON key) | Default | What it does |
|---|---|---|
| `chaseMaxRange` | `0.0` | Chase start range in blocks (0 = unlimited) |
| `comboAnimGeneration` | `4` | Combat animation generation: 1 original, 2 twins, 3 BT3, 4 centred BT3 rush |
| `hakaiChannelTicks` | `40` | Hakai channel length ticks |
| `hakaiKiCost` | `60.0f` | Hakai KI cost |
| `hakaiMaxRange` | `15.0` | Hakai range in blocks |
| `hakaiTargetGlow` | `true` | Outline the Hakai target while the channel runs |
| `kiProjectileMaxSize` | `320.0f` | Creator/runtime size ceiling |
| `kiProjectileMaxSpeed` | `32.0f` | Creator/runtime speed ceiling |
| `migrateCustomNpcsWorldData` | `true` | Migrate CustomNPCs world data to My NPCs on load |
| `npcMeleeHeightRule` | `true` | NPC melee reaches targets a block or two up/down (off: old straight-line distance) |
| `npcNumericDamage` | `10.0f` | Damage for profiled NPC numeric mode |
| `npcSayEnabled` | `true` | CustomNPCs npc.say() and NPC executeCommand OP chat |
| `parallelQuestEnabled` | `true` | Parallel quests |
| `sparkingReleaseLimit` | `225` | Release ceiling while Sparking, in percent |
| `vanishMaxRange` | `7.0` | Vanish max range |
| `xenoNpcSizeScalesHitbox` | `true` | Native XenoNPC hitbox follows Display Size |
