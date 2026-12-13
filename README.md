# TAOM AIO Compatibility Patch

> [!CAUTION]
> **Read this before you download.**
> Download the mod here: [TAOM-AIO-Compat-v1.5.73.zip](https://github.com/MinimalCash63/TAOM-AIO-Compat/releases/download/v1.5.73/TAOM-AIO-Compat-v1.5.73.zip) (also under [Releases](https://github.com/MinimalCash63/TAOM-AIO-Compat/releases/latest)). Don't use the green Code → Download ZIP button; it has no mod in it. Drag the `TAOM-AIO-Compat` folder from the zip into your Bannerlord `Modules` folder.

Website: [minimalcash63.github.io/TAOM-MODS](https://minimalcash63.github.io/TAOM-MODS/), with both TAOM mods and a link to Coodsz's TAOM co-op tools.

Makes popular Bannerlord mods work with TAOM (Tales from the Age of Men) 2.0.41 or newer on Bannerlord 1.5.7. Single player only for now. Checked with TAOM 2.0.42. It doesn't edit or replace those mods; install them from their own pages.

Current version: v1.5.73.

> [!NOTE]
> **Libraries:** TAOM provides Harmony, ButterLib, UIExtenderEx and Mod Configuration Menu itself. Keep its four library entries ticked, right after TAOM Dependencies and above Native. Don't install separate copies or the old Nexus dependency patch.

> [!NOTE]
> **Not showing in the launcher?** The folder is probably one level too deep. `Modules\TAOM-AIO-Compat` must hold `SubModule.xml` and `bin` directly; if it holds another `TAOM-AIO-Compat` folder, move that one into `Modules`.

> [!NOTE]
> **Immortalis:** covered by one Diplomacy setting and the switches "Armour kinds for Immortalis" and "TAOM's rules next to Immortalis". They do nothing unless Immortalis TAOM is ticked.

> [!WARNING]
> **TAOM Voices:** don't tick TAOM Voices on Bannerlord 1.5.7.

> [!NOTE]
> **Co-op:** single player only for now. While Coop is ticked, TAOM uses the game's standard UI instead of its own, even in single player. Many of this module's switches turn themselves off, and Co-op adds its own characters to your save, so keep saves made with Coop ticked apart from your single-player saves.

## What's new since v1.5.24

- Update notice: the module tells you at the main menu when a newer version is out (see "Update notice").
- Bodyguards: escorts in towns, castles and villages work again, and hideout escorts join before the boss fight (single player). Guard pay is part of the daily wage, your culture's own guard troop comes first, TAOM's creatures are not picked as guards, and no escort walks into an enemy-held settlement.
- Diplomacy: works inside TAOM's rules on its kingdom buttons, fiefs in peace terms follow TAOM's sides, TAOM's scripted wars gain no war-weariness, TAOM's fief vote runs first, and its English texts use Middle-earth words. Each part has its own setting.
- Fourberie: recruits are TAOM troops of the town's people at TAOM's prices, castle stealth works in TAOM's castles, realm rulers are protected from its schemes, and its bandit bands take TAOM's real bandit troops.
- Middle-earth sellswords: four new mercenary companies in new campaigns (Dunland, Rhûn, Far Harad, Khand).
- Your realm: a realm you lead hires no mercenary company of the other side of the War of the Ring.
- Hold the Line: TAOM's battle AI leads formations, and line keeping follows each people's discipline.
- Party Quality: TAOM's tiers up to 10, TAOM's party names kept, rating names for each people.
- Xorberax's Legacy: banks tied to the town treasury; your own kingdom's lords never plunder your vault.
- Dismemberment Plus: heroes and the player can lose their head, an AI cut chance, troll blood, and an optional limit on cut parts.
- Improved Garrisons: a TAOM defaults button, a template reset, texts in 12 languages, and the English tutorial names TAOM troops.
- Tier Visual: TAOM-style tier colours, and a tier line on volunteers you can't recruit yet.
- More Formation Banners: back flags follow TAOM's banner rule (infantry only, one in ten, none for trolls, Nazgul, Sauron or bandits).
- Immersive Battlefields and Realistic Blood: new switches. TAOM's horn blowers only, order sounds where its captains don't run, no second order voice; beasts and trolls bleed like people with their hide as armour.
- The Fourberie fixes are now this module's own work.
- v1.5.53: RTS Camera, BattleSize Resized and RBM are no longer covered; their switches and settings are gone.
- v1.5.54: the settings page is tidied up. Every entry has a new name and description, and the entries are sorted into one group per mod. Saved settings are kept; every setting does the same as before.
- v1.5.55: the Dual Wield switch, everything for TAOM Voices and everything for Limitless are gone. More Formation Banners loses its limit on back flags in very big battles, which read Limitless' numbers. Diplomacy's lower war exhaustion per casualty now applies while Immortalis is ticked.
- v1.5.56: new switch "Horn blowers in battles and sieges" (single player). TAOM's horn blowers, until now only in TAOM's muster battles, also in campaign battles, sieges, sally-outs and Custom Battles started without the muster: on each side of 30 men or more, one soldier in every formation of 10 or more sounds his people's TAOM horn when the formation starts to attack or to march, with TAOM's rally. Male Men, Orcs and Uruks on foot raise a horn; others only sound it. Elves use TAOM's elf horn and Dwarves TAOM's spare second horn. With Immersive Battlefields, a side with a living horn blower hears only TAOM's horn on a charge.
- v1.5.57: new switch "Armour kinds for Immortalis" (single player; only with Immortalis TAOM ticked). Immortalis' armour material rule knows no TAOM or Armory armour, so it does nothing on TAOM gear. With the switch on, the patch tells Immortalis which of those pieces are mail, scale or plate. The setting "Armour kinds follow" chooses how: by TAOM's tiers, by the look of the piece, or (default) by the look for heavy, elite and lords' armour only. Pieces listed as metal stop most sword and axe cuts, arrows and thrusts, maces and hammers hit as before, and a swing no longer carries on through a soldier in metal armour. No file of Immortalis is changed.
- v1.5.58: new switch "TAOM's rules next to Immortalis" (single player; only with Immortalis TAOM ticked). With TAOM, Immortalis changes a few things TAOM sets itself. Three settings, on by default, keep TAOM's own: the starting gold of a new campaign (2,000 to 4,000 by people, not Immortalis' 15,000), TAOM's looters and bandit party sizes (Immortalis would remove the looters and double other bandit parties), and TAOM's companion limit. In Immortalis' mode "TAOM only", TAOM's Smart Cavalry AI and Charge Knockdown follow TAOM's own settings again. Immortalis' party sizes, its Household and its handling of fallen soldiers and dead mounts stay as Immortalis has them. No file and no saved setting of Immortalis is changed.
- v1.5.59: two new switches under "TAOM itself". "Hide unused vanilla items" (single player) takes the game's own gear that nobody in a TAOM campaign wears out of shops, loot, workshop output and prizes, and keeps the vanilla gear TAOM's troops do wear in the towns of the peoples who wear it. "TAOM names for vanilla items" gives 146 vanilla items a Middle-earth name and puts a people's tag in front of 449 pieces (451 since v1.5.68).
- v1.5.60: three new switches for Artem's mods Artem Core, Artems Cinematic Combat and Artems Cinematic Charges (single player; each does nothing unless its mod is ticked). They keep TAOM's creatures out of the cinematic moves, which are made for human bodies, stop cinematic moves where Cinematic Combat cannot finish them, and stop your mouse and keys from starting moves for your hero while you command from above in Immortalis' RTS view or on TAOM's Seat of Seeing. With Immortalis ticked, AI soldiers do not sprint. No file of Artem's mods is included or changed.
- v1.5.62: new switch "Tournaments: one bet, in round one" under "TAOM itself" (single player). One bet per tournament, before your round one match, instead of one before every round.
- v1.5.63: mod buttons on TAOM's map bar (single player). Retinues' Troops button keeps its icon, Artem Core's calendar sits right of TAOM's clock, Diplomacy's war bar sits below TAOM's War of the Ring bar, an optional Fourberie button is next to the calendar (off by default), and TAOM's own Fiefs and Cheats buttons get TAOM's icons and names.
- v1.5.64: switches for Artems Lively Animations and Artems Better Party Visuals (single player). Lively's wounds only on bodies made for them and never on anyone who can dual wield, dwarves and hill trolls keep a spear-and-shield stance, fleeing men keep their weapons, one wound slow-down next to Immortalis, tournament rounds get harder again; Better Party Visuals' map figures get their own race, none for spider broods and none for foreign parties while TAOM hides troop counts, no War Sails ship check, and spacing for TAOM's smaller figures.
- v1.5.65: switch for Artems Chariots (single player). TAOM's Wainrider chariots keep TAOM's rider animations and riders of Artem's chariot use his; two tier 6 chariot troops for Rhûn and Khand; Middle-earth names and set prices for his chariot items, carts out of shops but lootable; his Calradian chariot troops hidden; his Hitch button can be turned off.
- v1.5.66: works with Immortalis TAOM 1.5.7.2, which renamed its module to ImmortalisTAOM, and still with the older ImmortalisTAOM148. Every Immortalis part (armour kinds, TAOM's rules next to Immortalis, the Diplomacy hold, the Lively and Artem guards) finds either one.
- v1.5.67: everything for AI Influence is gone. The switch "Prices follow tier" is gone: TAOM's own prices apply, also in a campaign started with it on. Artems Chariots: the Chariot Team now costs 167,757 and each cart 9,759, together 177,516, the price of TAOM's own Wainrider War Chariot; the Hitch button is off by default, but a setting saved as on in an older version stays on, so untick it in Mod Options. Co-op is no longer on the covered list: single player only for now.
- v1.5.68: in a new campaign a town's shop no longer starts with other peoples' gear; five more vanilla pieces are not for sale; the Falchion is Harad's and the Steppe War Bow is Rhûn's; new switch "Each people's own stealth kit and enlistment bow" under "TAOM itself" (single player); Xorberax's Legacy: bleeding soldiers slow down instead of standing still.
- v1.5.69: new switch for Smithing Essentials by Andthorn (TAOM Edition): when you deliver an armour or horse armour order, the piece is not put on the lord who ordered it, so lords keep the gear TAOM gives them.
- v1.5.70: the load order and the credits name Music from the Waning Age by TheBoyys in place of TAOM - Age of the Ring Music. No switch changed.
- v1.5.71: the game's own launcher sorts the covered mods below this module and LOTRLOME_Armory above it; one switch that fails at start-up no longer stops the others; fixes for the Lively Animations, Middle-earth sellswords and Xorberax's Legacy switches (see the release notes). No switch added or removed.
- v1.5.72: at start-up the module logs which TAOM it found and checks the TAOM parts each switch uses; a switch whose TAOM part is missing stands aside and a message at the main menu names it. The public and the Patreon TAOM are handled the same way. No switch added or removed.
- v1.5.73: every text of this module follows the game's language, in the 12 languages TAOM has besides English (Brazilian Portuguese, Simplified Chinese, Traditional Chinese, German, French, Italian, Japanese, Korean, Polish, Russian, Spanish and Turkish). English stays the default where a text has no translation. The translations are machine translations, not checked by a native speaker; they are in the module's folder `ModuleData\Languages\<language folder>`, with the English of every text in `taom_aio_strings_english.xml` as a reference. Corrections are welcome: open an issue here and name the language and the text. The culture tags on troop and item names use TAOM's own wording in each language. Hold the Line: while "Only TAOM's bracing spears can brace" is on, Hold the Line's "Minimum spear length" setting only affects the spears on that list. No switch added or removed.
- My Little Warband is not covered; leave it unticked.

## What each switch does

Each mod has its own group in Mod Options (MCM), on the "TAOM AIO Compatibility Patch" page. The first entry of a group is the mod's main switch; the settings under it need that switch. A switch only does something when its mod is ticked. Main switches need a restart; each setting's description says whether it needs a restart, applies from the next battle or can be changed mid-game. Many switches have extra settings under them.

- Retinues: its Troops button on TAOM's map bar, and its editor button on TAOM's encyclopedia pages.
- Hold the Line: its Depth morale works under TAOM; TAOM's battle AI leads, culture discipline, TAOM's brace list, and a faster cavalry check for big battles.
- Bodyguards: no crash entering towns, castles and villages; escorts there and in hideouts (single player); pay in the daily wage; your culture's guard troop; its button on TAOM's hero page.
- Xorberax's Legacy: TAOM's trolls, mumakil, spiders and Sauron keep TAOM's own hit rules; banks tied to the town treasury; bleeding soldiers under its Deadly Combat slow down as its setting "Unit Speed Reduction Rate During Bleedout" says, instead of standing still (new in v1.5.68).
- Improved Garrisons: TAOM's party, food and money rules stay in charge, with its garrison costs on top; TAOM defaults button.
- Dual Wield: no switch needed. Dual Wield 0.10.9 ships the corrected TAOM troop list itself; use 0.10.9 or newer. No separate Dual Wield - TAOM module needed.
- Dismemberment Plus: dismemberment that fits TAOM's races; creatures are never cut.
- Party Quality: doesn't reveal parties that TAOM's Hidden Hosts keeps hidden; TAOM's tiers and names.
- TAOM escape menu: every button fits in the pause menu.
- Diplomacy (single player): Diplomacy works inside TAOM's diplomacy rules; its civil wars are off.
- Fourberie (single player): guards against errors with TAOM's races and items; TAOM troops, prices and bandits.
- Your realm: no mercenaries of the other side (single player).
- Horn blowers in battles and sieges (single player, new in v1.5.56).
- Armour kinds for Immortalis (single player, new in v1.5.57): adds TAOM's and the Armory's armour pieces to Immortalis' armour list in memory, so its armour material rule and weapon cut-through work on them. Does nothing unless Immortalis TAOM is ticked; turns itself off with a message if a new Immortalis keeps its list differently.
- TAOM's rules next to Immortalis (single player, new in v1.5.58): keeps TAOM's starting gold, TAOM's looters and bandit sizes and TAOM's companion limit while Immortalis TAOM is ticked, each with its own setting. Does nothing unless Immortalis is ticked. Off: Immortalis runs as its author made it.
- Vanilla items (new in v1.5.59, two switches under "TAOM itself"): "Hide unused vanilla items" (single player) makes 385 vanilla pieces that nobody in a TAOM campaign wears, and 30 that are only in arena and children's sets, not for sale; they no longer turn up in shops, loot, workshop output or prizes. Vanilla gear that TAOM's troops do wear is sold in the towns of the peoples who wear it, by TAOM's own market rules, and markets are cleared of pieces that do not belong there at campaign start and once a day. New in v1.5.68: when a new campaign is set up, TAOM's own market filter runs once more after the game's workshops have stocked the towns, so a town's shop does not start with other peoples' gear (new campaigns only, not loaded saves). Five more vanilla pieces that only the game itself hands out (Cleaver, Simple Long Axe, Beggar Robe, Tempered Steel Short Straight Sword, Leafblade Throwing Knife) are not for sale. The Falchion is Harad's weapon and the Steppe War Bow is Rhûn's; a few troops of other peoples carry a weapon of their own people instead. Six Armory weapons that TAOM files under a people only by their id, for example the Mirkwood spears, get that people's culture, so TAOM's market filter takes them out of other peoples' towns. Nothing is deleted or saved; your inventory, stashes and old saves are not touched; prices and stats are not changed. "TAOM names for vanilla items" gives 146 vanilla items a Middle-earth name and shows a people's tag in front of 451 pieces worn by one people, for example "[Harwan] Sashed Scarlet Robe"; display only. The names in the 12 other languages are machine translations.
- Each people's own stealth kit and enlistment bow (single player, new in v1.5.68, one switch under "TAOM itself", on by default, restart needed): TAOM gives every people the game's one shared stealth kit. With this on, each of the 30 peoples has a stealth kit in gear its own troops wear, for its heroes and for the player; in an existing save only heroes who still wear the untouched old kit are changed. The enlistment kits of Khand, Shaghana, Abanissa and Harad hand out a bow of that people in place of Rhûn's Steppe War Bow: four new bows, copies of the Steppe War Bow with one stat changed. Known: about a third of the kit pieces show a neighbouring people's tag, because TAOM dresses those peoples in a neighbour's gear (for example Goblins in [Mordor] pieces and Ered Luin in [Erebor] pieces). If this module is removed later, the four bows turn into "Trash Item" in a save; the stealth kits use only existing items.
- Tournaments: one bet, in round one (single player, new in v1.5.62, under "TAOM itself", on by default, restart needed): in the game you may bet before every round of a tournament, up to TAOM's "Max Bet Per Round" (15,000 by default) each time. With this switch you bet once, before your round one match; after that bet, and from round two on, the Bet button stays off until the tournament ends. Put the whole amount in at once, and close the bet window with Cancel: clicking outside it places the bet shown. With TAOM's default cap a won tournament pays back at most about 60,000 (120,000 with Deep Pockets).
- Mod buttons on TAOM's map bar (single player, new in v1.5.63, four entries in four groups, restart needed): TAOM shows its own map bar in place of the game's, so buttons that other mods put on the game's bar were missing. Retinues' Troops button keeps Retinues' own icon also after TAOM reloads its icons (part of the Retinues switch). "Map bar: icons for Fiefs and Cheats" (under "TAOM itself", on) gives TAOM's Fiefs button, and its Cheats button while TAOM's cheat menu is on, TAOM's own icons and names. "Artem's calendar on TAOM's map bar" (Artem Core, on) puts Artem Core's own calendar button right of TAOM's clock; a click opens the calendar and pauses time. "Diplomacy's war bar below TAOM's" (Diplomacy, on) moves Diplomacy's war exhaustion bar below TAOM's War of the Ring bar, so it no longer covers it. "Fourberie button on the map bar" (Fourberie, off by default) adds a button with the game's roguery icon next to the calendar that does the same as Fourberie's base key (Ctrl+F unless you changed it). Only icons that already exist in TAOM, the game or the mod are used; no file of TAOM, the game or any mod is changed.
- Artems Lively Animations and Artems Better Party Visuals (single player, new in v1.5.64, two main switches in their own groups, restart needed; each does nothing unless its mod by Artem is ticked): "Artems Lively Animations with TAOM": dwarves, trolls, Sauron, the Nazgûl, Saruman, TAOM's other creatures, bodies of unknown shape and anyone who can dual wield get no wounds and no scared reaction from Lively; your hero is wounded like everyone else unless he can dual wield (while "Wounds only on bodies made for them" is on), or unless you turn on "Your hero is spared from wounds"; dwarves and hill trolls with spear and shield use TAOM's own animations for Lively's new stance; fleeing men keep their weapons; next to Immortalis' "Wounded men fight worse" only Immortalis slows the wounded; tournament rounds get harder again as in the game. "Artems Better Party Visuals with TAOM": the extra map figures get their own race, spider broods get none, foreign parties get none while TAOM's "Hide Exact Troop Counts" is on, the War Sails ship part does not run every frame, and the figures are spaced for TAOM's figure size. No file of Artem's mods is included or changed; his mods come from his Patreon page (patreon.com/ArtemOfficial).
- Artems Chariots (single player, new in v1.5.65, one main switch with five settings in its own group; does nothing unless Artems Chariots by Artem is ticked): TAOM's Wainrider chariots keep TAOM's rider animations, while riders of Artem's chariot use his and get their usual animations back when they step down; two new tier 6 troops ride his chariot, the [Rhûn] Wainrider Chariot (from Wainrider Horseman, on into TAOM's Wainrider Swift-Chariot) and the [Khand] Variag Charioteer (from Loke-Rim Cavalry, so lords of Rhûn and Khand both get them); his items get Middle-earth names and set prices (Chariot Team 167,757, each cart 9,759: together the price of TAOM's own Wainrider War Chariot), the carts are not sold in shops but can be looted, and his four Greek bronze pieces are neither sold nor looted; his two Calradian chariot troops are hidden; his Hitch button is off by default (a team costs far more than the two horses it is made from) and can be turned on mid-game. Load Artems Chariots after LOTRLOME_Armory and before this module. Do not untick Artems Chariots or this module in a campaign whose parties hold the new troops or his items. No file of Artem's is included or changed; his mods come from his Patreon page (patreon.com/ArtemOfficial).
- Artem's mods (single player, new in v1.5.60; three main switches in the groups "Artem Core", "Artems Cinematic Combat" and "Artems Cinematic Charges", each does nothing unless its mod is ticked): "Artem Core with TAOM": dwarves, trolls, Sauron, the Nazgûl, TAOM's other creatures and the crews of mumak towers stay out of kill moves, matched combat, masterstrikes, charges, bleed-outs and mercy kills and do not sprint or dodge, and so does anyone another mod has made unkillable, such as TAOM's tower gunners; orcs, uruks and goblins take part unless you turn their setting off. "Artems Cinematic Combat with TAOM": hits start no cinematic moves in sally-outs and other missions where Cinematic Combat never finishes them; a fighter left unkillable after a kill move can be hurt again; your inputs start no moves for your hero while you are in Immortalis' RTS view or on TAOM's Seat of Seeing; an optional setting, off by default, makes Cinematic Combat's checks lighter in big battles. "Artems Cinematic Charges with TAOM": while Immortalis is ticked, AI soldiers do not sprint (the formation sprint key then does nothing for them, though its message still shows). The patch only holds single steps of Artem's mods back in memory during battles. Tick Artem's mods below this module. Off: his mods run as he made them.
- Smithing Essentials (TAOM Edition, new in v1.5.69, one switch in its own group, on by default, restart needed; does nothing unless Smithing Essentials is ticked): when you deliver an armour or horse armour order, Smithing Essentials puts the piece on the lord who ordered it if it is better than his own, whatever his people or mount. With the switch "Lords keep TAOM's gear when you deliver an order" on, the piece is not put on him, so lords keep the gear TAOM gives them; you are still paid and get the experience, and the lord's party still gets its troop. Off: Smithing Essentials' own behaviour. Use the author's TAOM Edition file and tick it after this module. Recommended in Smithing Essentials' own options: "Learn recipes by crafting" and "Disassembly grants additional research" off. Research hands out recipes for gear of every people; with both off, a recipe comes from taking a piece apart. No file of Smithing Essentials is included or changed.
- Middle-earth sellswords: four mercenary companies in new campaigns.
- More Formation Banners: back flags follow TAOM's banner rule.
- Immersive Battlefields: sounds only, on your PC.
- Realistic Blood: looks only, on your PC.
- TAOM item names: an item's culture tag comes first, e.g. "[Mordor] Fine Uruk Sword VI".
- Tier Visual: weighted troops (×2, ×3) keep their tier colour; TAOM colours; tier line on locked recruit slots.
- Culture tags on troop names: TAOM's caravan troops, militia and spider riders get a culture tag, e.g. "[Erebor] Caravan Guard". TAOM 2.0.42 tags most of them itself; this switch skips names that already have a tag.

Some options of the covered mods that work against TAOM are held off while their switch is on. `README.txt` in the module folder has the details for every switch.

## Update notice

Once per game start, at the main menu, the module asks GitHub for the newest release number of this mod. When a newer version is out, one message says so, with a button that opens the TAOM Mods website. Each new version is announced once. No internet or an error: nothing shows.

The check is one request to GitHub's public API for this repository's latest release. Like any web request, GitHub sees your IP address. Nothing else is sent.

To turn it off, switch off "Check for updates at the main menu" (applies from the next start).

The notice works from v1.5.49 on, so players on v1.5.24 hear about this version here or on the website.

## Requirements

- Bannerlord 1.5.7
- TAOM 2.0.41 or newer, with TAOM.Dependencies (checked with 2.0.42)

## Install

1. Install TAOM and the mods you want from their own pages.
2. Put the `TAOM-AIO-Compat` folder from the zip into Bannerlord's `Modules` folder. To update, replace the old folder.
3. In the launcher, tick "TAOM AIO Compatibility Patch" below TAOM Map and above the other mods it covers. Only Artems Chariots goes above it.

## Mods and load order

Load order on Bannerlord 1.5.7, top to bottom in the launcher:

1. TAOM Dependencies 2.0.42
2. Harmony (provided by TAOM.Dependencies)
3. ButterLib (provided by TAOM.Dependencies)
4. UIExtenderEx (provided by TAOM.Dependencies)
5. MBOptionScreen / MCM (provided by TAOM.Dependencies)
6. Native 1.5.7
7. SandBox Core 1.5.7
8. Sandbox 1.5.7
9. StoryMode 1.5.7
10. CustomBattle 1.5.7
11. Birth and Aging Options 1.5.7
12. LOTRLOME Armory 2.0.42
13. Dual Wield 0.10.9
14. TAOM 2.0.42
15. TAOM Map 2.0.42
16. Artems Chariots 1.0.2
17. TAOM AIO Compatibility Patch 1.5.73
18. Smithing Essentials 4.2.0 (TAOM Edition)
19. Music from the Waning Age 1.4.7
20. Xorberax's Legacy 1.0.8.8
21. Diplomacy 1.5.7
22. Fourberie 1.5.7.2
23. Bodyguards Reloaded 1.2.13
24. Dismemberment Plus 2.0.8.8
25. Realistic Blood 1.1.8
26. Perfect Fire Arrows 6.8.4
27. Immersive Battlefields 3.7.0
28. More Formation Banners 1.0.7
29. Party Quality 1.2.3
30. Tier Visual 1.4.6
31. Improved Garrisons 4.3.1.0
32. Hold the Line b0.2.5
33. TAOM Extra Loading Screens 1.0.2
34. Artem Core 1.0.5
35. Artems Cinematic Combat 1.5.0.2
36. Artems Cinematic Charges 1.0.6.1
37. Artems Lively Animations 1.3.7
38. Artems Better Party Visuals 1.0.8
39. Artems Nostalgic Conversation 1.0.8
40. Artems Better UI Visuals 1.0.5
41. Immortalis TAOM 1.5.7.2

Everything below TAOM Map is optional, apart from this module. Leave out the mods you don't use and keep the ones you do use in the same order.

- Artems Chariots is the only covered mod that goes above this module. Artem's other mods go below it, and Immortalis TAOM last.
- Smithing Essentials, if you use it: use the author's TAOM Edition file and tick it right after this module.
- Music from the Waning Age, if you use it: it needs TAOM 2.0.42. Untick and remove TAOM - Age of the Ring Music if you still have it.
- Retinues, if you use it: tick it after Bodyguards Reloaded.

## Known issues

- Very big sieges can still slow the game down once the walls break. Keep the siege battle size at 4000 to 8000.
- Bodyguards' hideout escorts may stand still instead of fighting. Escorts are not added in battles where another lord commands.
- Middle-earth sellswords: the Spears of Far Harad's leaders look Haradrim. The companies come only with new campaigns.
- More Formation Banners' banner-bearer interval setting has no effect under TAOM.

## Reporting bugs

Open an issue with your mod list and `Documents\Mount and Blade II Bannerlord\Logs\taom_aio_compat.log` renamed to `.txt`. Remove your Steam id and user name first.

## Credits

- Immortalis by Forever: TAOM edition "Immortalis TAOM" (works with 1.5.7.2, module ImmortalisTAOM, and the older ImmortalisTAOM148) ([Nexus 15088](https://www.nexusmods.com/mountandblade2bannerlord/mods/15088)), main page ([Nexus 14892](https://www.nexusmods.com/mountandblade2bannerlord/mods/14892)); no Immortalis file is included or changed; downloads and bug reports for Immortalis itself belong there
- Artem Core, Artems Cinematic Combat, Artems Cinematic Charges, Artems Lively Animations, Artems Better Party Visuals and Artems Chariots by Artem ([Patreon](https://www.patreon.com/ArtemOfficial)); no file of his is included or changed; downloads and bug reports for his mods belong on his page
- Smithing Essentials by Andthorn ([Nexus 14782](https://www.nexusmods.com/mountandblade2bannerlord/mods/14782)). No file of his is included or changed.
- Music from the Waning Age by TheBoyys ([Nexus 9990](https://www.nexusmods.com/mountandblade2bannerlord/mods/9990)). This module has no switch for it. No file of theirs is included or changed.
- Retinues by bolaft ([Nexus 8847](https://www.nexusmods.com/mountandblade2bannerlord/mods/8847))
- Hold the Line - Infantry AI by UirosRios ([Nexus 14409](https://www.nexusmods.com/mountandblade2bannerlord/mods/14409))
- Bodyguards - Companion Escort Overhaul by Exiur, based on Bodyguards by carbon198 ([Nexus 9492](https://www.nexusmods.com/mountandblade2bannerlord/mods/9492))
- Xorberax's Legacy and Dismemberment Plus by TheSchwarz1, original mods by Xorberax ([Nexus 3462](https://www.nexusmods.com/mountandblade2bannerlord/mods/3462), [Nexus 2190](https://www.nexusmods.com/mountandblade2bannerlord/mods/2190)), used with his permission. None of his files are included; get his mods from their own pages.
- Improved Garrisons by Sidies ([Nexus 688](https://www.nexusmods.com/mountandblade2bannerlord/mods/688))
- Party Quality by ormuszeus ([Nexus 12979](https://www.nexusmods.com/mountandblade2bannerlord/mods/12979))
- Diplomacy by the Diplomacy Team ([Nexus 832](https://www.nexusmods.com/mountandblade2bannerlord/mods/832))
- Fourberie by Spinozart1 ([Nexus 2969](https://www.nexusmods.com/mountandblade2bannerlord/mods/2969))
- Tier Visual by Alex822007 ([Nexus 12004](https://www.nexusmods.com/mountandblade2bannerlord/mods/12004)). Files not included; install the original.
- Immersive Battlefields by ShutUpMalfoy ([Nexus 4633](https://www.nexusmods.com/mountandblade2bannerlord/mods/4633))
- More Formation Banners by hinsterbender ([Nexus 12845](https://www.nexusmods.com/mountandblade2bannerlord/mods/12845))
- Realistic Blood by Ulfkarl ([Nexus 8328](https://www.nexusmods.com/mountandblade2bannerlord/mods/8328))
- Dual Wield by the TAOM mod developers
- Bannerlord Co-op by the Bannerlord Co-op team: this module only reads whether Co-op is running, so it can stand aside. None of its files or code are included.

None of these mods' files are included.

## License

Free to use, ask to copy. Use it in your own games. Don't re-upload it or share changed copies without permission. See [LICENSE](LICENSE).
