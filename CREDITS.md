# Asset credits and licences

Downloaded textures and scans are CC0 (public domain) unless a table below says otherwise. Models marked **CC BY** are used under the Creative Commons Attribution 4.0 licence (https://creativecommons.org/licenses/by/4.0/); they were reduced in polygon count and texture size, and some were recoloured or re-rigged for the game.

Made with Godot Engine 4.3 (MIT licence, https://godotengine.org/license).

## Textures from ambientCG (https://ambientcg.com, CC0)

Downloaded as 2K-JPG and converted by `tools/acg_convert.ps1` into `assets/textures/pbr/<set>_a.png` (albedo), `_n.png` (OpenGL normal) and `_orm.png` (AO / roughness / metalness).

| Game set | ambientCG asset | Used for |
|---|---|---|
| marble | Marble014 | temples, columns, statues |
| marble_dark | Marble016 | dark temple walls |
| stone | PavingStones153 | dry-stone walls |
| stone_old | Rock030 | ruins, weathered rock |
| cave | Rock051 | caves of the Depths |
| ground | Ground103 | earth and paths |
| tiles | PavingStones128 | slab and paved floors |
| wood | Wood049 | doors, crates, beams |
| bark | Bark012 | tree trunks |
| bronze | Metal008 | armour, braziers, trim |
| bronze_old | Metal013 | old bronze, torches, shields |
| iron | Metal017 | chains, iron gear |
| steel | Metal032 | blades |
| gold | Metal048A | gilding, divine armour |
| leather | Leather033A | straps, belts, pteruges, bracers |
| cloth | Fabric036 | linen weave (normal map) on chitons, capes and banners |


## Models from Poly Haven (https://polyhaven.com, CC0)

The 1k glTF files are in `assets/models/polyhaven/`. `tools/bake_props.gd` reduced them to game budgets in `assets/models/baked/`.

| Model | Author(s) | Triangles (original → in game) | Used for |
|---|---|---|---|
| rock_moss_set_01 (6 rocks) | Kless Gyzen | 63,127 → 1.5–2.9k each | boulders in chapters 1 and 3 |
| rock_moss_set_02 (7 rocks) | Kless Gyzen | 57,647 → 2.0–4.7k each | boulders in chapters 1 and 3 |
| rock_07 | Jenelle van Heerden | 27,830 → 7.1k | boulders in chapters 2, 4 and 5 |
| rock_09 | Jenelle van Heerden | 23,280 → 4.0k | boulders in chapters 2, 4 and 5 |
| stone_01 | Dario Barresi, Rico Cilliers | 71,916 → 4.2k | boulders in chapters 2, 4 and 5 |
| rock_face_02 | Dario Barresi, Rico Cilliers | 29,566 → 7.9k | boulders in chapters 2, 4 and 5 |
| ceramic_vase_01, ceramic_vase_02 | James Ray Cock | about 2.6k → 2.6–3.2k | vessel shapes, dressed in game terracotta or bronze |
| planter_pot_clay | Amal Kumar | 3,080 | clay pots at torches |
| fern_02 | Rob Tuytel, Rico Cilliers | 6,232 → 4.2k | undergrowth in the olive groves of chapter 1 |
| dead_tree_trunk | Rob Tuytel | 101,802 → 5.4k | fallen limbs beside dead trees |


## Sculpture scans (added 2026-11-26)

All from Poly Haven (https://polyhaven.com), licence CC0 1.0. Downloaded with tools/ph_fetch.ps1 and reduced with tools/bake_props.gd.

| Model | Used as |
|---|---|
| marble_bust_01 | marble busts on the tops of temple walls |
| lion_head | bronze lion masks on stone walls |
| bull_head | bronze bull masks in the bronze maze (chapter 7) |
| horse_head | colossal bronze horse head on the chapter 5 horizon |
| horse_statue_01 | rearing marble horse on the chapter 1 horizon |


## Characters and weapons from Sketchfab (added 2026-11-26)

Downloaded from https://sketchfab.com . Licence CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/) unless marked CC0. Driven at runtime by the procedural rigs through scripts/characters/skin_model.gd.

| File | Title, author | Licence | Used as |
|---|---|---|---|
| minotaur.glb | "Minotaur Berserker - Free Game-Ready Character" by Yury Misiyuk (@Tim0) | CC BY | Asterion, the minotaur |
| skeleton.glb | "Skeleton animated" by danielmclogan | CC BY | the dead of Tartarus |
| gladiator.glb | "Gladiator" by huyunited | CC BY | Arkon, the hero |
| cyclops.glb | "Cyclops Rig" by DM-913 (@SuperKapoo913) | CC BY | cyclops |
| xiphos.glb | "Xiphos (Non-Historical)" by HaysterModelling | CC BY | soldiers' swords |
| bronze_sword.glb | "Bronze Sword Mycean" by Ryoce | CC BY | bronze swords |
| spartan_shield.glb | "PBR Spartan Shield" by ferociousindustries.matthias | CC BY | hoplite shields |
| gold_shield.glb | "Hoplite Shield" by MenOfMena | CC BY | gilded shields |
| labrys.glb | "Decorative Double-Bladed Battle Axe" by ArmsMuseum | CC0 | the minotaur's labrys |
| spear.glb | "Spear" by DafVader | CC BY | spears |
| mace.glb | "Medieval Steel Mace (Game Model)" by makivic | CC BY | maces |

## Motion capture (added 2026-11-26)

"Sword And Shield Pack" (49 animations) from Mixamo (https://www.mixamo.com), Adobe. Mixamo animations are royalty-free for use in games and other projects. Files are in assets/anims/mixamo_sword_shield/ and are converted to game clips by tools/mocap_convert.gd (assets/anims/mocap_clips.json).

## HD enemy bodies from Sketchfab (added 2026-12-01)
Loaded only in the HD edition (HumanoidRig.SKINS_HI). Licence CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/).
| File | Work and author | Licence | Used for |
|---|---|---|---|
| undead_soldier.glb | "Cursed Undead Soldier Rig" by DM-913 (sketchfab.com/SuperKapoo913) | CC BY | hoplites, archers, phalanx |
| golden_guard.glb | "Armored Guard Knight Rig" by DM-913 (sketchfab.com/SuperKapoo913) | CC BY | golden hoplites, the warden |
| iron_knight.glb | "Strong Knight" by DJMaesen (sketchfab.com/bumstrum) | CC BY | the brute |
| bronze_knight.glb | "Medieval Knight - Sculpture - Game ready" by by__Rx (sketchfab.com/by__Rx) | CC BY | the bronze guardian |

## HD scans, set 2 (added 2026-12-01)

All from Poly Haven (https://polyhaven.com), licence CC0 1.0. Downloaded with tools/ph_fetch.ps1 and baked only for the HD edition with `tools/bake_props.gd --hi` (`<id>_hi.res`).

| Model | Used as |
|---|---|
| island_tree_01, island_tree_02 | Mediterranean pines in place of the modelled olives |
| grass_medium_01, grass_medium_02, flower_gazania, flower_ursinia | wild grass and flowers around trees and in meadows |
| dead_quiver_trunk, dead_tree_trunk_02, root_cluster_01 | dead trees and their roots |
| boulder_01, namaqualand_boulder_02, namaqualand_boulder_05 | more boulder shapes |
| moon_rock_01, moon_rock_03, moon_rock_05 | grey stone at the edge of the world (chapter 10) |
| wooden_crate_01, wooden_crate_02, wine_barrel_01 | crates and barrels you can shove or break |
| ceramic_vase_03, ceramic_vase_04, ceramic_pot, jug_01, brass_pot_01 | urns, amphorae and offerings at torches (dressed in game terracotta or bronze) |
| ornate_war_hammer | the bronze guardian's war hammer (tools/bake_weapons.gd) |
## HD museum scans and Greek models, set 3 (added 2026-12-03)

From Sketchfab,  baked only for the HD edition with `tools/bake_props.gd --hi`
(sources in assets/models/polyhaven/<id>/, textures reduced to 2048/1024).
CC BY 4.0: https://creativecommons.org/licenses/by/4.0/ — CC0 1.0: https://creativecommons.org/publicdomain/zero/1.0/

| Id | Work and author | Licence | Used as |
|---|---|---|---|
| apollo_belvedere | "Apollo Belvedere" by Rigsters (sketchfab.com/rigsters) | CC BY | wall-top statue; colossus over Thessara |
| laocoon | "Laocoon and His Sons" by Rigsters (sketchfab.com/rigsters) | CC BY | wall-top statue; colossus in Tartarus |
| lion_serpent | "Lion Crushing a Serpent" by Rigsters (sketchfab.com/rigsters) | CC BY | wall-top statue; colossus at the Gate of Night |
| young_satyr | "Young Satyr drinking Wine" by Rigsters (sketchfab.com/rigsters) | CC BY | wall-top statue; colossus in the Moonlit Wilds |
| zeus_statue | "Zeus Statue" by Mariano Oliva (sketchfab.com/asphaltango) | CC BY | colossus by the Palace of the Gods |
| nike_samothrace | "Nike of Samothrace" by Nazzareno Giannelli (sketchfab.com/nazzarenogiannelli) | CC BY | wall-top statue; colossi at the palace and harbour |
| discobolus | "The Discobolus of Myron" by re1monsen (sketchfab.com/re1monsen) | CC BY | wall-top statue; colossus by the coliseum |
| young_centaur | "Sculpture Young Centaur (Smiling Centaur)" by Virtual Museums of Małopolska (sketchfab.com/WirtualneMuzeaMalopolski) | CC0 | wall-top statue; colossus in the Moonlit Wilds |
| stone_griffin | "Stone Griffin, Downing College, Cambridge" by Thomas Flynn (sketchfab.com/nebulousflynn) | CC BY | griffins on the ancient gates |
| caryatid | "Caryatid - Ancient Greece Collection (Low)" by GARYOSAVAN (sketchfab.com/garyosavan) | CC BY | caryatids in place of some columns |
| medusa_statue | "Medusa Statue" by Igrium (sketchfab.com/Sam54123) | CC BY | gorgon busts on wall tops |
| cerberus_bust | "Cerberus" by SeducedPigeon / Sian Knight (sketchfab.com/seducedpigeon) | CC BY | three-headed bust on the gates and walls of Tartarus |
| hoplite_warrior | "Hoplite Warrior" by Casey DeDore (sketchfab.com/caseydedore) | CC BY | a petrified hoplite in the Moonlit Wilds |
| centaur_rider | "Centaur" by Grigorii Ischenko (sketchfab.com/grigoriyarx) | CC BY | a petrified centaur in the Moonlit Wilds |
| corinthian_helmet | "PBR Corinthian Helmet" by Timothy Hsu (sketchfab.com/timothyhsu) | CC BY | war trophies in the blood temple and coliseum |
| neck_amphora | "1970.16 Neck Amphora" by Cleveland Museum of Art (sketchfab.com/clevelandart) | CC0 | painted amphora among the vessels |
| ancient_potteries | "Ancient potteries" by Skodvirr (sketchfab.com/skodvirr) | CC BY | painted pots among the vessels |
