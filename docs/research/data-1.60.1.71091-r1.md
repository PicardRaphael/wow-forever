# data: 1.60.1.71091 r3 → r1

Candidate : `<cache>/candidates/1.60.1.71091` (données d3a1e7be9338).

| Règle | Changements |
| --- | --- |
| changement confirmé (confirmed_changes.json) | 0 |
| valeur du client là où le dépôt avait null | 0 |
| certitude du talent | 53 |
| champ ajouté | 0 |
| champ retiré | 0 |
| métadonnée | 69 |
| fichier ajouté (décodé du client) | 0 |
| fichier remplacé (décodé du client) | 0 |
| fichier retiré (retired_files) | 0 |
| état du jeu (plafond de la bêta, meta.json game_state) | 0 |
| valeur d'un fichier décodé (spell_scaling.json, character_scaling.json) | 0 |
| règles de lecture ou d'origine, valeurs écrites à la main (decode_rules.json, origins.json, mechanics.json du dépôt) | 0 |
| règle de lecture dépassée (talent gardé, à relire, certitude suppose, hors des calculs) | 0 |
| hors règles (refusé) | 0 |

## État du jeu

- plafond de la bêta : 30 (reporté de la révision 3 ; source observation ; certitude certain)

## Certitudes

53 talent(s) : FC-71037 → FC-71091 :

wandSpecialization, improvedChanneling, missileBarrage, arcaneSubtlety, magicAbsorption, arcaneConcentration, arcaneResilience, arcaneGeometry, arcaneImpact, arcaneBlast, arcaneShielding, improvedCounterspell, arcaneMeditation, arcaneWrath, presenceOfMind, arcaneMind, arcaneInstability, arcanePower, incineration, accelerant, ignite, flameThrowing, impact, burningSoul, improvedFlamestrike, pyroblast, wakeOfFire, improvedScorch, improvedFireWard, hotStreak, masterOfElements, criticalMass, blastWave, firePower, combustion, frostWarding, improvedFrostbolt, precision, iceShards, frostbite, improvedFrostNova, permafrost, frostChanneling, improvedBlizzard, iceLance, arcticReach, iceBlock, shatter, improvedConeOfCold, coldSnap, fingersOfFrost, wintersChill, iceBarrier

## Champs ajoutés

- spells.json : source (16)
- talents.json : source (53)

Provenance · version 1.60.1.71091 r1 · données 6cf83b9b1464 · générée 2026-12-09T08:26:26Z · fraîcheur silent · certitude certain · registre 80/152 · hypothèses : candidate <cache>/candidates/1.60.1.71091 (données d3a1e7be9338) sur la version 1.60.1.71037 (nouvelle version 1.60.1.71091)

## Report à la main

- gardé : 174
- réappliqué : 0
- remplacé : 0
- perdu : 0

## Entrées des moteurs

- mage_leveling : différentes
- pvp_dr : différentes

## Valeurs changées

mage_leveling : xp_bonuses.json, 1 autre valeur changée.

| Classe | Entité | Champ | Avant | Après |
| --- | --- | --- | --- | --- |
| xp_bonuses.json | food | n°8 spell | 1248381 | 1248377 |
| xp_bonuses.json | food | n°12 item | 5525 | 6290 |
| xp_bonuses.json | food | n°12 name | Boiled Clams | Brilliant Smallfish |
| xp_bonuses.json | food | n°12 spell | 1248377 | 1249500 |
| xp_bonuses.json | food | n°12 buff_spell | 1248406 | 1249519 |
| xp_bonuses.json | food | n°13 item | 6290 | 6888 |
| xp_bonuses.json | food | n°13 name | Brilliant Smallfish | Herb Baked Egg |
| xp_bonuses.json | food | n°13 spell | 1249500 | 1248377 |
| xp_bonuses.json | food | n°13 buff_spell | 1249519 | 1248406 |
| xp_bonuses.json | food | n°14 item | 6888 | 6890 |
| xp_bonuses.json | food | n°14 name | Herb Baked Egg | Smoked Bear Meat |
| xp_bonuses.json | food | n°14 spell | 1248377 | 1248380 |
| xp_bonuses.json | food | n°14 buff_spell | 1248406 | 1248422 |
| xp_bonuses.json | food | n°15 item | 6890 | 12224 |
| xp_bonuses.json | food | n°15 name | Smoked Bear Meat | Crispy Bat Wing |
| xp_bonuses.json | food | n°15 spell | 1248380 | 1248379 |
| xp_bonuses.json | food | n°15 buff_spell | 1248422 | 1248421 |
| xp_bonuses.json | food | n°16 item | 12224 | 249865 |
| xp_bonuses.json | food | n°16 name | Crispy Bat Wing | Peace Tea |
| xp_bonuses.json | food | n°16 spell | 1248379 | 1249920 |
| xp_bonuses.json | food | n°16 kind | Nutritious Food | Nutritious Drink |
| xp_bonuses.json | food | n°16 buff_spell | 1248421 | 1249927 |
| xp_bonuses.json | food | n°17 item | 249865 | 249871 |
| xp_bonuses.json | food | n°17 name | Peace Tea | Venomous Smoothie |
| xp_bonuses.json | food | n°17 spell | 1249920 | 1249914 |
| xp_bonuses.json | food | n°17 buff_spell | 1249927 | 1249926 |
| xp_bonuses.json | food | n°18 item | 249871 | 250079 |
| xp_bonuses.json | food | n°18 name | Venomous Smoothie | Tasty Raptor Bites |
| xp_bonuses.json | food | n°18 spell | 1249914 | 1248379 |
| xp_bonuses.json | food | n°18 kind | Nutritious Drink | Nutritious Food |
| xp_bonuses.json | food | n°18 buff_spell | 1249926 | 1248421 |
| xp_bonuses.json | food | n°19 item | 250079 | 287973 |
| xp_bonuses.json | food | n°19 name | Tasty Raptor Bites | Tender Wolf Steak |
| xp_bonuses.json | food | n°19 spell | 1248379 | 1248395 |
| xp_bonuses.json | food | n°19 buff_spell | 1248421 | 1248420 |
| xp_bonuses.json | food | n°20 item | 287973 | 287974 |
| xp_bonuses.json | food | n°20 name | Tender Wolf Steak | Grilled Squid |
| xp_bonuses.json | food | n°20 spell | 1248395 | 1249522 |
| xp_bonuses.json | food | n°20 buff_spell | 1248420 | 1249523 |
| xp_bonuses.json | food | n°21 item | 287974 | 724 |
| xp_bonuses.json | food | n°21 name | Grilled Squid | Goretusk Liver Pie |
| xp_bonuses.json | food | n°21 required_level | 1 | 5 |
| xp_bonuses.json | food | n°21 spell | 1249522 | 1248384 |
| xp_bonuses.json | food | n°21 buff_spell | 1249523 | 1248422 |
| xp_bonuses.json | food | n°22 item | 724 | 733 |
| xp_bonuses.json | food | n°22 name | Goretusk Liver Pie | Westfall Stew |
| xp_bonuses.json | food | n°22 spell | 1248384 | 1248687 |
| xp_bonuses.json | food | n°22 buff_spell | 1248422 | null |
| xp_bonuses.json | food | n°22 buff_name | Well Fed | null |
| xp_bonuses.json | food | n°22 buff_duration_ms | 900000 | null |
| xp_bonuses.json | food | n°23 item | 733 | 1082 |
| xp_bonuses.json | food | n°23 name | Westfall Stew | Redridge Goulash |
| xp_bonuses.json | food | n°23 spell | 1248687 | 1248383 |
| xp_bonuses.json | food | n°23 buff_spell | null | 1248421 |
| xp_bonuses.json | food | n°23 buff_name | null | Well Fed |
| xp_bonuses.json | food | n°23 buff_duration_ms | null | 900000 |
| xp_bonuses.json | food | n°24 item | 1082 | 2683 |
| xp_bonuses.json | food | n°24 name | Redridge Goulash | Crab Cake |
| xp_bonuses.json | food | n°25 item | 2683 | 2684 |
| xp_bonuses.json | food | n°25 name | Crab Cake | Coyote Steak |
| xp_bonuses.json | food | n°25 spell | 1248383 | 1248382 |
| xp_bonuses.json | food | n°25 buff_spell | 1248421 | 1248420 |
| xp_bonuses.json | food | n°26 item | 2684 | 2687 |
| xp_bonuses.json | food | n°26 name | Coyote Steak | Dry Pork Ribs |
| xp_bonuses.json | food | n°26 spell | 1248382 | 1248384 |
| xp_bonuses.json | food | n°26 buff_spell | 1248420 | 1248422 |
| xp_bonuses.json | food | n°27 item | 2687 | 3220 |
| xp_bonuses.json | food | n°27 name | Dry Pork Ribs | Blood Sausage |
| xp_bonuses.json | food | n°28 item | 3220 | 3662 |
| xp_bonuses.json | food | n°28 name | Blood Sausage | Crocolisk Steak |
| xp_bonuses.json | food | n°28 spell | 1248384 | 1248382 |
| xp_bonuses.json | food | n°28 buff_spell | 1248422 | 1248420 |
| xp_bonuses.json | food | n°29 item | 3662 | 3726 |
| xp_bonuses.json | food | n°29 name | Crocolisk Steak | Big Bear Steak |
| xp_bonuses.json | food | n°29 spell | 1248382 | 1248384 |
| xp_bonuses.json | food | n°29 buff_spell | 1248420 | 1248422 |
| xp_bonuses.json | food | n°30 item | 3726 | 4592 |
| xp_bonuses.json | food | n°30 name | Big Bear Steak | Longjaw Mud Snapper |
| xp_bonuses.json | food | n°30 spell | 1248384 | 1249506 |
| xp_bonuses.json | food | n°30 buff_spell | 1248422 | 1249519 |
| xp_bonuses.json | food | n°31 item | 4592 | 5095 |
| xp_bonuses.json | food | n°31 name | Longjaw Mud Snapper | Rainbow Fin Albacore |
| xp_bonuses.json | food | n°31 spell | 1249506 | 1249501 |
| xp_bonuses.json | food | n°31 buff_spell | 1249519 | 1249520 |
| xp_bonuses.json | food | n°32 item | 5095 | 5476 |
| xp_bonuses.json | food | n°32 name | Rainbow Fin Albacore | Fillet of Frenzy |
| xp_bonuses.json | food | n°32 spell | 1249501 | 1249505 |
| xp_bonuses.json | food | n°32 buff_spell | 1249520 | 1249521 |
| xp_bonuses.json | food | n°33 item | 5476 | 5479 |
| xp_bonuses.json | food | n°33 name | Fillet of Frenzy | Crispy Lizard Tail |
| xp_bonuses.json | food | n°33 spell | 1249505 | 1248381 |
| xp_bonuses.json | food | n°33 buff_spell | 1249521 | 1248406 |
| xp_bonuses.json | food | n°34 item | 5479 | 6316 |
| xp_bonuses.json | food | n°34 name | Crispy Lizard Tail | Loch Frenzy Delight |
| xp_bonuses.json | food | n°34 spell | 1248381 | 1249502 |
| xp_bonuses.json | food | n°34 buff_spell | 1248406 | 1249521 |
| xp_bonuses.json | food | n°35 item | 5526 | 12213 |
| xp_bonuses.json | food | n°35 name | Clam Chowder | Carrion Surprise |
| xp_bonuses.json | food | n°36 item | 6316 | 249866 |
| xp_bonuses.json | food | n°36 name | Loch Frenzy Delight | Royal Tea |
| xp_bonuses.json | food | n°36 spell | 1249502 | 1249921 |
| xp_bonuses.json | food | n°36 kind | Nutritious Food | Nutritious Drink |
| xp_bonuses.json | food | n°36 buff_spell | 1249521 | 1249927 |
| xp_bonuses.json | food | n°37 item | 12213 | 249872 |
| xp_bonuses.json | food | n°37 name | Carrion Surprise | Slimy Smoothie |
| xp_bonuses.json | food | n°37 spell | 1248381 | 1249915 |
| xp_bonuses.json | food | n°37 kind | Nutritious Food | Nutritious Drink |
| xp_bonuses.json | food | n°37 buff_spell | 1248406 | 1249926 |
| xp_bonuses.json | food | n°38 item | 249866 | 250077 |
| xp_bonuses.json | food | n°38 name | Royal Tea | Twice-Spiced Raptor Slice |
| xp_bonuses.json | food | n°38 spell | 1249921 | 1248383 |
| xp_bonuses.json | food | n°38 kind | Nutritious Drink | Nutritious Food |
| xp_bonuses.json | food | n°38 buff_spell | 1249927 | 1248421 |
| xp_bonuses.json | food | n°39 item | 249872 | 250080 |
| xp_bonuses.json | food | n°39 name | Slimy Smoothie | Breakfast Omelette |
| xp_bonuses.json | food | n°39 spell | 1249915 | 1248381 |
| xp_bonuses.json | food | n°39 kind | Nutritious Drink | Nutritious Food |
| xp_bonuses.json | food | n°39 buff_spell | 1249926 | 1248406 |
| xp_bonuses.json | food | n°40 item | 250077 | 263509 |
| xp_bonuses.json | food | n°40 name | Twice-Spiced Raptor Slice | Skywall Souffle |
| xp_bonuses.json | food | n°40 spell | 1248383 | 1248377 |
| xp_bonuses.json | food | n°40 buff_spell | 1248421 | 1248406 |
| xp_bonuses.json | food | n°41 item | 250080 | 263512 |
| xp_bonuses.json | food | n°41 name | Breakfast Omelette | Pincer Bites |
| xp_bonuses.json | food | n°41 spell | 1248381 | 1248379 |
| xp_bonuses.json | food | n°41 buff_spell | 1248406 | 1248421 |
| xp_bonuses.json | food | n°42 item | 263509 | 268912 |
| xp_bonuses.json | food | n°42 name | Skywall Souffle | Expiring Crab Cake |
| xp_bonuses.json | food | n°42 spell | 1248377 | 1248381 |
| xp_bonuses.json | food | n°43 item | 263512 | 268913 |
| xp_bonuses.json | food | n°43 name | Pincer Bites | Expiring Crocolisk Steak |
| xp_bonuses.json | food | n°43 spell | 1248379 | 1248381 |
| xp_bonuses.json | food | n°43 buff_spell | 1248421 | 1248406 |
| xp_bonuses.json | food | n°44 item | 268912 | 21072 |
| xp_bonuses.json | food | n°44 name | Expiring Crab Cake | Smoked Sagefish |
| xp_bonuses.json | food | n°44 required_level | 5 | 10 |
| xp_bonuses.json | food | n°44 spell | 1248381 | 1249504 |
| xp_bonuses.json | food | n°44 buff_spell | 1248406 | 1249520 |
| xp_bonuses.json | food | n°45 item | 268913 | 1017 |
| xp_bonuses.json | food | n°45 name | Expiring Crocolisk Steak | Seasoned Wolf Kabob |
| xp_bonuses.json | food | n°45 required_level | 5 | 15 |
| xp_bonuses.json | food | n°45 spell | 1248381 | 1248387 |
| xp_bonuses.json | food | n°45 buff_spell | 1248406 | 1248420 |
| xp_bonuses.json | food | n°46 item | 21072 | 2685 |
| xp_bonuses.json | food | n°46 name | Smoked Sagefish | Succulent Pork Ribs |
| xp_bonuses.json | food | n°46 required_level | 10 | 15 |
| xp_bonuses.json | food | n°46 spell | 1249504 | 1248389 |
| xp_bonuses.json | food | n°46 buff_spell | 1249520 | 1248422 |
| xp_bonuses.json | food | n°47 item | 1017 | 3664 |
| xp_bonuses.json | food | n°47 name | Seasoned Wolf Kabob | Crocolisk Gumbo |
| xp_bonuses.json | food | n°48 item | 2685 | 3665 |
| xp_bonuses.json | food | n°48 name | Succulent Pork Ribs | Curiously Tasty Omelet |
| xp_bonuses.json | food | n°48 spell | 1248389 | 1248386 |
| xp_bonuses.json | food | n°48 buff_spell | 1248422 | 1248406 |
| xp_bonuses.json | food | n°49 item | 3664 | 3666 |
| xp_bonuses.json | food | n°49 name | Crocolisk Gumbo | Gooey Spider Cake |
| xp_bonuses.json | food | n°49 spell | 1248387 | 1248386 |
| xp_bonuses.json | food | n°49 buff_spell | 1248420 | 1248406 |
| xp_bonuses.json | food | n°50 item | 3665 | 3727 |
| xp_bonuses.json | food | n°50 name | Curiously Tasty Omelet | Hot Lion Chops |
| xp_bonuses.json | food | n°50 spell | 1248386 | 1248387 |
| xp_bonuses.json | food | n°50 buff_spell | 1248406 | 1248420 |
| xp_bonuses.json | food | n°51 item | 3666 | 3729 |
| xp_bonuses.json | food | n°51 name | Gooey Spider Cake | Soothing Turtle Bisque |
| xp_bonuses.json | food | n°52 item | 3727 | 4593 |
| xp_bonuses.json | food | n°52 name | Hot Lion Chops | Bristle Whisker Catfish |
| xp_bonuses.json | food | n°52 spell | 1248387 | 1249508 |
| xp_bonuses.json | food | n°52 buff_spell | 1248420 | 1249521 |
| xp_bonuses.json | food | n°53 item | 3729 | 5480 |
| xp_bonuses.json | food | n°53 name | Soothing Turtle Bisque | Lean Venison |
| xp_bonuses.json | food | n°53 spell | 1248386 | 1248389 |
| xp_bonuses.json | food | n°53 buff_spell | 1248406 | 1248422 |
| xp_bonuses.json | food | n°54 item | 4593 | 12209 |
| xp_bonuses.json | food | n°54 name | Bristle Whisker Catfish | Lean Wolf Steak |
| xp_bonuses.json | food | n°54 spell | 1249508 | 1248387 |
| xp_bonuses.json | food | n°54 buff_spell | 1249521 | 1248420 |
| xp_bonuses.json | food | n°55 item | 5480 | 12210 |
| xp_bonuses.json | food | n°55 name | Lean Venison | Roast Raptor |
| xp_bonuses.json | food | n°55 spell | 1248389 | 1248388 |
| xp_bonuses.json | food | n°55 buff_spell | 1248422 | 1248421 |
| xp_bonuses.json | food | n°56 item | 5527 | 12214 |
| xp_bonuses.json | food | n°56 name | Goblin Deviled Clams | Mystery Stew |
| xp_bonuses.json | food | n°57 item | 12209 | 249867 |
| xp_bonuses.json | food | n°57 name | Lean Wolf Steak | Root Tea |
| xp_bonuses.json | food | n°57 spell | 1248387 | 1249922 |
| xp_bonuses.json | food | n°57 kind | Nutritious Food | Nutritious Drink |
| xp_bonuses.json | food | n°57 buff_spell | 1248420 | 1249927 |
| xp_bonuses.json | food | n°58 item | 12210 | 249873 |
| xp_bonuses.json | food | n°58 name | Roast Raptor | Mrrggl Smrrthle |
| xp_bonuses.json | food | n°58 spell | 1248388 | 1249916 |
| xp_bonuses.json | food | n°58 kind | Nutritious Food | Nutritious Drink |
| xp_bonuses.json | food | n°58 buff_spell | 1248421 | 1249926 |
| xp_bonuses.json | food | n°59 item | 12214 | 3728 |
| xp_bonuses.json | food | n°59 name | Mystery Stew | Tasty Lion Steak |
| xp_bonuses.json | food | n°59 required_level | 15 | 25 |
| xp_bonuses.json | food | n°59 spell | 1248386 | 1248391 |
| xp_bonuses.json | food | n°59 buff_spell | 1248406 | 1248420 |
| xp_bonuses.json | food | n°60 item | 249867 | 4457 |
| xp_bonuses.json | food | n°60 name | Root Tea | Barbecued Buzzard Wing |
| xp_bonuses.json | food | n°60 required_level | 15 | 25 |
| xp_bonuses.json | food | n°60 spell | 1249922 | 1248392 |
| xp_bonuses.json | food | n°60 kind | Nutritious Drink | Nutritious Food |
| xp_bonuses.json | food | n°60 buff_spell | 1249927 | 1248421 |
| xp_bonuses.json | food | n°61 item | 249873 | 4594 |
| xp_bonuses.json | food | n°61 name | Mrrggl Smrrthle | Rockscale Cod |
| xp_bonuses.json | food | n°61 required_level | 15 | 25 |
| xp_bonuses.json | food | n°61 spell | 1249916 | 1249511 |
| xp_bonuses.json | food | n°61 kind | Nutritious Drink | Nutritious Food |
| xp_bonuses.json | food | n°61 buff_spell | 1249926 | 1249521 |
| xp_bonuses.json | food | n°62 item | 3728 | 6038 |
| xp_bonuses.json | food | n°62 name | Tasty Lion Steak | Giant Clam Scorcho |
| xp_bonuses.json | food | n°62 spell | 1248391 | 1248390 |
| xp_bonuses.json | food | n°62 buff_spell | 1248420 | 1248406 |
| xp_bonuses.json | food | n°63 item | 4457 | 8364 |
| xp_bonuses.json | food | n°63 name | Barbecued Buzzard Wing | Mithril Head Trout |
| xp_bonuses.json | food | n°63 spell | 1248392 | 1249509 |
| xp_bonuses.json | food | n°63 buff_spell | 1248421 | 1249519 |
| xp_bonuses.json | food | n°64 item | 4594 | 10841 |
| xp_bonuses.json | food | n°64 name | Rockscale Cod | Goldthorn Tea |
| xp_bonuses.json | food | n°64 spell | 1249511 | 1249906 |
| xp_bonuses.json | food | n°64 kind | Nutritious Food | Nutritious Drink |
| xp_bonuses.json | food | n°64 buff_spell | 1249521 | null |
| xp_bonuses.json | food | n°64 buff_name | Well Fed | null |
| xp_bonuses.json | food | n°64 buff_duration_ms | 900000 | null |
| xp_bonuses.json | food | n°65 item | 6038 | 12215 |
| xp_bonuses.json | food | n°65 name | Giant Clam Scorcho | Heavy Kodo Stew |
| xp_bonuses.json | food | n°66 item | 8364 | 12216 |
| xp_bonuses.json | food | n°66 name | Mithril Head Trout | Spiced Chili Crab |
| xp_bonuses.json | food | n°66 spell | 1249509 | 1248392 |
| xp_bonuses.json | food | n°66 buff_spell | 1249519 | 1248421 |
| xp_bonuses.json | food | n°67 item | 10841 | 13851 |
| xp_bonuses.json | food | n°67 name | Goldthorn Tea | Hot Wolf Ribs |
| xp_bonuses.json | food | n°67 spell | 1249906 | 1248391 |
| xp_bonuses.json | food | n°67 kind | Nutritious Drink | Nutritious Food |
| xp_bonuses.json | food | n°67 buff_spell | null | 1248420 |
| xp_bonuses.json | food | n°67 buff_name | null | Well Fed |
| xp_bonuses.json | food | n°67 buff_duration_ms | null | 900000 |
| xp_bonuses.json | food | n°68 item | 12215 | 20074 |
| xp_bonuses.json | food | n°68 name | Heavy Kodo Stew | Heavy Crocolisk Stew |
| xp_bonuses.json | food | n°68 spell | 1248390 | 1248391 |
| xp_bonuses.json | food | n°68 buff_spell | 1248406 | 1248420 |
| xp_bonuses.json | food | n°69 item | 12216 | 249868 |
| xp_bonuses.json | food | n°69 name | Spiced Chili Crab | Triage Tea |
| xp_bonuses.json | food | n°69 spell | 1248392 | 1249923 |
| xp_bonuses.json | food | n°69 kind | Nutritious Food | Nutritious Drink |
| xp_bonuses.json | food | n°69 buff_spell | 1248421 | 1249927 |
| xp_bonuses.json | food | n°70 item | 13851 | 249874 |
| xp_bonuses.json | food | n°70 name | Hot Wolf Ribs | Calcified Smoothie |
| xp_bonuses.json | food | n°70 spell | 1248391 | 1249917 |
| xp_bonuses.json | food | n°70 kind | Nutritious Food | Nutritious Drink |
| xp_bonuses.json | food | n°70 buff_spell | 1248420 | 1249926 |
| xp_bonuses.json | food | n°71 item | 20074 | 250073 |
| xp_bonuses.json | food | n°71 name | Heavy Crocolisk Stew | Raging Raptor Ribs |
| xp_bonuses.json | food | n°71 spell | 1248391 | 1248392 |
| xp_bonuses.json | food | n°71 buff_spell | 1248420 | 1248421 |
| xp_bonuses.json | food | n°72 item | 249868 | 250074 |
| xp_bonuses.json | food | n°72 name | Triage Tea | Bear Brisket |
| xp_bonuses.json | food | n°72 spell | 1249923 | 1248393 |
| xp_bonuses.json | food | n°72 kind | Nutritious Drink | Nutritious Food |
| xp_bonuses.json | food | n°72 buff_spell | 1249927 | 1248422 |
| xp_bonuses.json | food | n°73 item | 249874 | 250078 |
| xp_bonuses.json | food | n°73 name | Calcified Smoothie | Giant Scrambled Eggs |
| xp_bonuses.json | food | n°73 spell | 1249917 | 1248390 |
| xp_bonuses.json | food | n°73 kind | Nutritious Drink | Nutritious Food |
| xp_bonuses.json | food | n°73 buff_spell | 1249926 | 1248406 |
| xp_bonuses.json | food | n°74 item | 250073 | 274971 |
| xp_bonuses.json | food | n°74 name | Raging Raptor Ribs | Briny Seafood Stew |
| xp_bonuses.json | food | n°74 spell | 1248392 | 1249510 |
| xp_bonuses.json | food | n°74 buff_spell | 1248421 | 1249520 |
| xp_bonuses.json | food | n°75 item | 250074 | 274976 |
| xp_bonuses.json | food | n°75 name | Bear Brisket | Plain Ol' Paletusk |
| xp_bonuses.json | food | n°76 item | 250078 | 21217 |
| xp_bonuses.json | food | n°76 name | Giant Scrambled Eggs | Sagefish Delight |
| xp_bonuses.json | food | n°76 required_level | 25 | 30 |
| xp_bonuses.json | food | n°76 spell | 1248390 | 1249507 |
| xp_bonuses.json | food | n°76 buff_spell | 1248406 | 1249520 |
| xp_bonuses.json | food | n°77 item | 274971 | 6887 |
| xp_bonuses.json | food | n°77 name | Briny Seafood Stew | Spotted Yellowtail |
| xp_bonuses.json | food | n°77 required_level | 25 | 35 |
| xp_bonuses.json | food | n°77 spell | 1249510 | 1249513 |
| xp_bonuses.json | food | n°78 item | 274976 | 12212 |
| xp_bonuses.json | food | n°78 name | Plain Ol' Paletusk | Jungle Stew |
| xp_bonuses.json | food | n°78 required_level | 25 | 35 |
| xp_bonuses.json | food | n°78 spell | 1248393 | 1248395 |
| xp_bonuses.json | food | n°78 buff_spell | 1248422 | 1248420 |
| xp_bonuses.json | food | n°79 item | 21217 | 12218 |
| xp_bonuses.json | food | n°79 name | Sagefish Delight | Monster Omelet |
| xp_bonuses.json | food | n°79 required_level | 30 | 35 |
| xp_bonuses.json | food | n°79 spell | 1249507 | 1248394 |
| xp_bonuses.json | food | n°79 buff_spell | 1249520 | 1248406 |
| xp_bonuses.json | food | n°80 item | 6887 | 13927 |
| xp_bonuses.json | food | n°80 name | Spotted Yellowtail | Cooked Glossy Mightfish |
| xp_bonuses.json | food | n°80 spell | 1249513 | 1249512 |
| xp_bonuses.json | food | n°80 buff_spell | 1249520 | 1249519 |
| xp_bonuses.json | food | n°81 item | 12212 | 13928 |
| xp_bonuses.json | food | n°81 name | Jungle Stew | Grilled Squid |
| xp_bonuses.json | food | n°81 spell | 1248395 | 1249522 |
| xp_bonuses.json | food | n°81 buff_spell | 1248420 | 1249523 |
| xp_bonuses.json | food | n°82 item | 12218 | 13929 |
| xp_bonuses.json | food | n°82 name | Monster Omelet | Hot Smoked Bass |
| xp_bonuses.json | food | n°82 spell | 1248394 | 1249522 |
| xp_bonuses.json | food | n°82 buff_spell | 1248406 | 1249523 |
| xp_bonuses.json | food | n°83 item | 13927 | 13930 |
| xp_bonuses.json | food | n°83 name | Cooked Glossy Mightfish | Filet of Redgill |
| xp_bonuses.json | food | n°83 spell | 1249512 | 1249514 |
| xp_bonuses.json | food | n°83 buff_spell | 1249519 | 1249521 |
| xp_bonuses.json | food | n°84 item | 13928 | 13931 |
| xp_bonuses.json | food | n°84 name | Grilled Squid | Nightfin Soup |
| xp_bonuses.json | food | n°84 spell | 1249522 | 1249513 |
| xp_bonuses.json | food | n°84 buff_spell | 1249523 | 1249520 |
| xp_bonuses.json | food | n°85 item | 13929 | 13932 |
| xp_bonuses.json | food | n°85 name | Hot Smoked Bass | Poached Sunscale Salmon |
| xp_bonuses.json | food | n°85 spell | 1249522 | 1249515 |
| xp_bonuses.json | food | n°85 buff_spell | 1249523 | 1249519 |
| xp_bonuses.json | food | n°86 item | 13930 | 17222 |
| xp_bonuses.json | food | n°86 name | Filet of Redgill | Spider Sausage |
| xp_bonuses.json | food | n°86 spell | 1249514 | 1248394 |
| xp_bonuses.json | food | n°86 buff_spell | 1249521 | 1248406 |
| xp_bonuses.json | food | n°87 item | 13931 | 18045 |
| xp_bonuses.json | food | n°87 name | Nightfin Soup | Tender Wolf Steak |
| xp_bonuses.json | food | n°87 spell | 1249513 | 1248395 |
| xp_bonuses.json | food | n°87 buff_spell | 1249520 | 1248420 |
| xp_bonuses.json | food | n°88 item | 13932 | 18254 |
| xp_bonuses.json | food | n°88 name | Poached Sunscale Salmon | Runn Tum Tuber Surprise |
| xp_bonuses.json | food | n°88 spell | 1249515 | 1248396 |
| xp_bonuses.json | food | n°88 buff_spell | 1249519 | 1248421 |
| xp_bonuses.json | food | n°89 item | 16766 | 249869 |
| xp_bonuses.json | food | n°89 name | Undermine Clam Chowder | Sunny Tea |
| xp_bonuses.json | food | n°89 spell | 1248394 | 1249924 |
| xp_bonuses.json | food | n°89 kind | Nutritious Food | Nutritious Drink |
| xp_bonuses.json | food | n°89 buff_spell | 1248406 | 1249927 |
| xp_bonuses.json | food | n°90 item | 17222 | 249875 |
| xp_bonuses.json | food | n°90 name | Spider Sausage | Spicy Smoothie |
| xp_bonuses.json | food | n°90 spell | 1248394 | 1249918 |
| xp_bonuses.json | food | n°90 kind | Nutritious Food | Nutritious Drink |
| xp_bonuses.json | food | n°90 buff_spell | 1248406 | 1249926 |
| xp_bonuses.json | food | n°91 item | 18045 | 250065 |
| xp_bonuses.json | food | n°91 name | Tender Wolf Steak | Savory Stag Sliders |
| xp_bonuses.json | food | n°91 spell | 1248395 | 1248397 |
| xp_bonuses.json | food | n°91 buff_spell | 1248420 | 1248422 |
| xp_bonuses.json | food | n°92 item | 18254 | 250076 |
| xp_bonuses.json | food | n°92 name | Runn Tum Tuber Surprise | Raptor Rouladen |
| xp_bonuses.json | food | n°93 item | 249869 | 286152 |
| xp_bonuses.json | food | n°93 name | Sunny Tea | Plated Armorfish |
| xp_bonuses.json | food | n°93 spell | 1249924 | 1319311 |
| xp_bonuses.json | food | n°93 kind | Nutritious Drink | Nutritious Food |
| xp_bonuses.json | food | n°93 buff_spell | 1249927 | 1319310 |
| xp_bonuses.json | food | n°94 item | 249875 | 8957 |
| xp_bonuses.json | food | n°94 name | Spicy Smoothie | Spinefin Halibut |
| xp_bonuses.json | food | n°94 required_level | 35 | 45 |
| xp_bonuses.json | food | n°94 spell | 1249918 | 1249514 |
| xp_bonuses.json | food | n°94 kind | Nutritious Drink | Nutritious Food |
| xp_bonuses.json | food | n°94 buff_spell | 1249926 | 1249521 |
| xp_bonuses.json | food | n°95 item | 250065 | 13933 |
| xp_bonuses.json | food | n°95 name | Savory Stag Sliders | Lobster Stew |
| xp_bonuses.json | food | n°95 required_level | 35 | 45 |
| xp_bonuses.json | food | n°95 spell | 1248397 | 1249516 |
| xp_bonuses.json | food | n°95 buff_spell | 1248422 | 1249520 |
| xp_bonuses.json | food | n°96 item | 250076 | 13934 |
| xp_bonuses.json | food | n°96 name | Raptor Rouladen | Mightfish Steak |
| xp_bonuses.json | food | n°96 required_level | 35 | 45 |
| xp_bonuses.json | food | n°96 spell | 1248396 | 1249515 |
| xp_bonuses.json | food | n°96 buff_spell | 1248421 | 1249519 |
| xp_bonuses.json | food | n°97 item | 286152 | 13935 |
| xp_bonuses.json | food | n°97 name | Plated Armorfish | Baked Salmon |
| xp_bonuses.json | food | n°97 required_level | 35 | 45 |
| xp_bonuses.json | food | n°97 spell | 1319311 | 1249516 |
| xp_bonuses.json | food | n°97 buff_spell | 1319310 | 1249520 |
| xp_bonuses.json | food | n°98 item | 8957 | 20452 |
| xp_bonuses.json | food | n°98 name | Spinefin Halibut | Smoked Desert Dumplings |
| xp_bonuses.json | food | n°98 spell | 1249514 | 1248401 |
| xp_bonuses.json | food | n°98 buff_spell | 1249521 | 1248422 |
| xp_bonuses.json | food | n°99 item | 13933 | 249870 |
| xp_bonuses.json | food | n°99 name | Lobster Stew | Sage's Tea |
| xp_bonuses.json | food | n°99 spell | 1249516 | 1249925 |
| xp_bonuses.json | food | n°99 kind | Nutritious Food | Nutritious Drink |
| xp_bonuses.json | food | n°99 buff_spell | 1249520 | 1249927 |
| xp_bonuses.json | food | n°100 item | 13934 | 249876 |
| xp_bonuses.json | food | n°100 name | Mightfish Steak | Wicked Smoothie |
| xp_bonuses.json | food | n°100 spell | 1249515 | 1249919 |
| xp_bonuses.json | food | n°100 kind | Nutritious Food | Nutritious Drink |
| xp_bonuses.json | food | n°100 buff_spell | 1249519 | 1249926 |
| xp_bonuses.json | food | n°101 item | 13935 | 250066 |
| xp_bonuses.json | food | n°101 name | Baked Salmon | Soaring Pamplona |
| xp_bonuses.json | food | n°101 spell | 1249516 | 1248400 |
| xp_bonuses.json | food | n°101 buff_spell | 1249520 | 1248421 |
| xp_bonuses.json | food | n°102 item | 20452 | 250067 |
| xp_bonuses.json | food | n°102 name | Smoked Desert Dumplings | Bat Hachee |
| xp_bonuses.json | food | n°102 spell | 1248401 | 1248400 |
| xp_bonuses.json | food | n°102 buff_spell | 1248422 | 1248421 |
| xp_bonuses.json | food | n°103 item | 249870 | 250068 |
| xp_bonuses.json | food | n°103 name | Sage's Tea | Savory Turtle Stew |
| xp_bonuses.json | food | n°103 spell | 1249925 | 1248398 |
| xp_bonuses.json | food | n°103 kind | Nutritious Drink | Nutritious Food |
| xp_bonuses.json | food | n°103 buff_spell | 1249927 | 1248406 |
| xp_bonuses.json | food | n°104 item | 249876 | 250069 |
| xp_bonuses.json | food | n°104 name | Wicked Smoothie | Flank au Poivre |
| xp_bonuses.json | food | n°104 spell | 1249919 | 1248399 |
| xp_bonuses.json | food | n°104 kind | Nutritious Drink | Nutritious Food |
| xp_bonuses.json | food | n°104 buff_spell | 1249926 | 1248420 |
| xp_bonuses.json | food | n°105 item | 250066 | 250070 |
| xp_bonuses.json | food | n°105 name | Soaring Pamplona | Bear Bruscitti |
| xp_bonuses.json | food | n°105 spell | 1248400 | 1248401 |
| xp_bonuses.json | food | n°105 buff_spell | 1248421 | 1248422 |
| xp_bonuses.json | food | n°106 item | 250067 | 250071 |
| xp_bonuses.json | food | n°106 name | Bat Hachee | Steaming Stag Steak |
| xp_bonuses.json | food | n°106 spell | 1248400 | 1248401 |
| xp_bonuses.json | food | n°106 buff_spell | 1248421 | 1248422 |
| xp_bonuses.json | food | n°107 item | 250068 | 250072 |
| xp_bonuses.json | food | n°107 name | Savory Turtle Stew | Swiftstrike Steak |
| xp_bonuses.json | food | n°107 spell | 1248398 | 1248399 |
| xp_bonuses.json | food | n°107 buff_spell | 1248406 | 1248420 |
| xp_bonuses.json | food | n°108 item | 250069 | 250075 |
| xp_bonuses.json | food | n°108 name | Flank au Poivre | Prehistoric Pulled Raptor |
| xp_bonuses.json | food | n°108 spell | 1248399 | 1248400 |
| xp_bonuses.json | food | n°108 buff_spell | 1248420 | 1248421 |
| xp_bonuses.json | food | n°109 item | 250070 | 267341 |
| xp_bonuses.json | food | n°109 name | Bear Bruscitti | Sweetpaw Jam |
| xp_bonuses.json | food | n°109 required_level | 45 | 55 |
| xp_bonuses.json | food | n°109 spell | 1248401 | 1294006 |
| xp_bonuses.json | food | n°109 buff_spell | 1248422 | null |
| xp_bonuses.json | food | n°109 buff_name | Well Fed | null |
| xp_bonuses.json | food | n°109 buff_duration_ms | 900000 | null |
| xp_bonuses.json | food | n°110 | {"item": 250071, "name": "Steaming Stag Steak", "required_level": 45, "spell": 1248401, "kind": "Nutritious Food", "buff_spell": 1248422, "buff_name": "Well Fed", "buff_duration_ms": 900000, "xp_aura": 1243969} | null |
| xp_bonuses.json | food | n°111 | {"item": 250072, "name": "Swiftstrike Steak", "required_level": 45, "spell": 1248399, "kind": "Nutritious Food", "buff_spell": 1248420, "buff_name": "Well Fed", "buff_duration_ms": 900000, "xp_aura": 1243969} | null |
| xp_bonuses.json | food | n°112 | {"item": 250075, "name": "Prehistoric Pulled Raptor", "required_level": 45, "spell": 1248400, "kind": "Nutritious Food", "buff_spell": 1248421, "buff_name": "Well Fed", "buff_duration_ms": 900000, "xp_aura": 1243969} | null |
| xp_bonuses.json | food | n°113 | {"item": 250081, "name": "Clam Linguine", "required_level": 45, "spell": 1248398, "kind": "Nutritious Food", "buff_spell": 1248406, "buff_name": "Well Fed", "buff_duration_ms": 900000, "xp_aura": 1243969} | null |
| xp_bonuses.json | food | n°114 | {"item": 267341, "name": "Sweetpaw Jam", "required_level": 55, "spell": 1294006, "kind": "Nutritious Food", "buff_spell": null, "buff_name": null, "buff_duration_ms": null, "xp_aura": 1243969} | null |

fiches PvP : Hunter, 2 autres valeurs changées.

| Classe | Entité | Champ | Avant | Après |
| --- | --- | --- | --- | --- |
| Hunter | dropped_nodes | 105003 reason | garé hors du canevas (PosY 39300 : dix fois la grille), non confirmé par Talents Forever 0.38.31.20261122 (Data.lua build 1.60.1.70755, généré le 2026-11-15, empreinte bf99d5c7e3ea) à la rangée 4, colonne 4 ; absent de l'arbre en jeu : relevé en jeu de l'utilisateur du 2026-10-08 (fenêtre des talents du Chasseur, arbre Marksmanship : Improved Stings affiché, Improved Serpent Sting absent) | garé hors du canevas (PosY 39300 : dix fois la grille), non confirmé par Talents Forever 0.38.33.20261123 (Data.lua build 1.60.1.70755, généré le 2026-11-15, empreinte 8633350d797d) à la rangée 4, colonne 4 ; absent de l'arbre en jeu : relevé en jeu de l'utilisateur du 2026-10-08 (fenêtre des talents du Chasseur, arbre Marksmanship : Improved Stings affiché, Improved Serpent Sting absent) |
| Hunter | parked_nodes | improvedSerpentSting talents_forever | Talents Forever 0.38.31.20261122 (Data.lua build 1.60.1.70755, généré le 2026-11-15, empreinte bf99d5c7e3ea) | Talents Forever 0.38.33.20261123 (Data.lua build 1.60.1.70755, généré le 2026-11-15, empreinte 8633350d797d) |
| Hunter | parked_nodes | improvedSerpentSting reason | garé hors du canevas (PosY 39300 : dix fois la grille), non confirmé par Talents Forever 0.38.31.20261122 (Data.lua build 1.60.1.70755, généré le 2026-11-15, empreinte bf99d5c7e3ea) à la rangée 4, colonne 4 : question ouverte à créer | garé hors du canevas (PosY 39300 : dix fois la grille), non confirmé par Talents Forever 0.38.33.20261123 (Data.lua build 1.60.1.70755, généré le 2026-11-15, empreinte 8633350d797d) à la rangée 4, colonne 4 : question ouverte à créer |
| Hunter | parked_nodes | improvedSerpentSting question | Hunter : Improved Serpent Sting (improvedSerpentSting, nœud 105003) est-il dans l'arbre en jeu ? Le client le garde hors du canevas (PosY 39300, dix fois la grille ; rangée 4, colonne 4 une fois corrigé) et Talents Forever 0.38.31.20261122 (Data.lua build 1.60.1.70755, généré le 2026-11-15, empreinte bf99d5c7e3ea) ne le confirme pas. Test : arbre de la classe en jeu ; réponse dans decode_rules.json (observed_absent ou observed_positions). | Hunter : Improved Serpent Sting (improvedSerpentSting, nœud 105003) est-il dans l'arbre en jeu ? Le client le garde hors du canevas (PosY 39300, dix fois la grille ; rangée 4, colonne 4 une fois corrigé) et Talents Forever 0.38.33.20261123 (Data.lua build 1.60.1.70755, généré le 2026-11-15, empreinte 8633350d797d) ne le confirme pas. Test : arbre de la classe en jeu ; réponse dans decode_rules.json (observed_absent ou observed_positions). |


## Correctifs du serveur

Porte : sans_correctifs ; candidate décodée sans correctifs du serveur, 0 valeur(s) correctif_serveur perdue(s).

Règle d'automatisme : écrire (décision 295 : installée d'elle-même, annulable).
- Paladin : position relevée pour un talent inconnu du client « improvedSealOfFury » : relevé écarté, le client 1.60.1.71091 fait foi ; ton observation datait de 1.60.1.71037
- moteurs aux entrées changées : mage_leveling
