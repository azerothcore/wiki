---
tableofcontents: 1
---

# Sniffing and Parsing

This guide is to assist in obtaining thorough sniffs with ymir.

| Step | Tool | What it does |
| --- | --- | --- |
| Sniffing | [ymir](https://github.com/TrinityCore/ymir) | Records every packet sent between the retail client and the server into a `.pkt` file. |
| Parsing | [WowPacketParser](https://github.com/TrinityCore/WowPacketParser) | Translates the `.pkt` file into readable text and SQL. |

This guide is written to assume you are familiar with both setting up and running the ymir sniffer. Instructions and software for parsing are in the WowPacketParser repository.

{% include important.html content="ymir (sniffer for Midnight 12.x, Classic 1.15.x, WotLK Classic 3.4.x, MoP Classic 5.5.x and Titan Classic 3.80.x) is no longer being developed. We highly suggest not using any other &quot;open-source&quot; sniffer: they are most likely a decompilation of ymir." %}

{% include warning.html content="There is no guaranteed safe way to gather sniffs, and you may face an account ban or suspension. Do this only at your own risk of your account and lost invested progress." %}

## Where to send sniffs

To contribute to AzerothCore with sniffs, upload the pkt file to [https://forms.gle/Y1Ka3wy11egTmF5y8](https://forms.gle/Y1Ka3wy11egTmF5y8).

{% include warning.html content="Do not sell or publicly post your pkt file as it contains highly sensitive information identifying the sniffing account used, from ip address, billing name, friends list, and various other personal information you do not want to have released on the internet." %}

## Starting off

1. Ensure your WoW `Cache` folder is cleared before starting your WoW client.
2. Ensure the proper version of the sniffer for your client is obtained and running before you start your WoW client. Keep the sniffer outside of the WoW folder.
3. Start the game and log in.
4. Play. The sniff is written to the `dump` folder next to the sniffer.
5. When you are done, close WoW normally and wait a few seconds for the sniffer to close by itself.

## What is sniffed while logging and playing

Anything that causes a packet to be sent or received gets logged by the sniffer.

| When | What is logged |
| --- | --- |
| At login | Everything from your **account** information, such as user name, full name for billing, expansions authorization, bnet friends list, and bshop transactions. |
| At character creation and character selection | Character names, class and race variations, and realm information. |
| During game play | Area information within visible range: NPCs, gameobjects, attack rotations, spells, auras, holiday content, phases, various stats, gossips, cutscene triggers and placements. |

## Obtaining specifics being logged

**Visual range** means the object only has to be visible to your character. **Interacted with** means you have to click it, talk to it or use it.

{% include note.html content="This list comes from the TrinityCore wiki and was written with the retail client in mind. For AzerothCore the most useful sniffs are those of WotLK Classic (3.4.x), then other versions where the content is unchanged. Some entries below, such as the pet journal, transmogs and the Brawlpub, do not exist in a WotLK client." %}

### NPCs

| What | How to get it logged |
| --- | --- |
| Display id | Just be in visual range. |
| Stats | Visual range. |
| Broadcasting random speech | Ensure you are in visible range. |
| Emotes | Ensure you are in visible range. |
| Equipment, gear load out | Just be in visual range. |
| NPC flag | Visual range, and must be interacted with. |
| Gossips | Must be interacted with. Each gossip option must be clicked on. |
| Professions list | Must be interacted with and viewed, does not have to be bought. |
| Vendor list | Must be interacted with and viewed, does not have to be bought. |
| Quest start, quest end | Must be in visible range with the `!` or `?` showing. Best interacted with to ensure the proper quest name is shown. |
| Loot | Kill the NPC and loot it. Loot only becomes accurate with many sniffs, the way Wowhead mines its data, since a single person will never kill a mob a thousand times. |
| Spell ids, effects and visuals | Visual range, and if possible be the receiving victim. |
| Attack rotation | Visual range. |
| Scripting | Visual range, and/or interaction. |
| Waypoints | Just be in visual range. You may have to follow the NPC to ensure accurate points and scripted random scenes are logged. |

### Gameobjects

| What | How to get it logged |
| --- | --- |
| Display id | Just be in visual range. |
| Gameobject flag | Visual range, and must be interacted with. |
| Type | Just be in visual range if it is not interactive. If it is interactive, you will need to click it. |
| Gossips | Must be interacted with. Each gossip option must be clicked on. |
| Quest start, quest end | Must be in visible range with the `!` or `?` showing. Best interacted with to ensure the proper quest name is shown. |
| Loot | Must be interacted with. If it is profession related, you must have the profession to view the loot. As with NPCs, loot only becomes accurate with many sniffs. |
| Scripting | Visual range, and/or interaction. |
| Waypoints | Just be in visual range. You may have to ride the transport or flight path to ensure accurate points and scripted random scenes are logged. |

### Pets

Same as [NPCs](#npcs), with a few exceptions:

| What | How to get it logged |
| --- | --- |
| Abilities | The pet must be captured and the pet journal viewed. |
| Stats | Must be viewed, as they vary by rarity and zone. |

### Mounts

Same as [NPCs](#npcs), with a few exceptions:

| What | How to get it logged |
| --- | --- |
| Select stats | The mount must be used to have its stats logged. |
| Restrictions | The mount must be used to see which restrictions are allowed, denied or both. |

### Items

Same as [Gameobjects](#gameobjects), with a few exceptions:

| What | How to get it logged |
| --- | --- |
| Quest start, in progress, end | Use the item, and/or have it in your possession for quest progression. |
| Spell item | The item must be used. |
| Charges | The item only has to be viewed or in your possession. |
| Restrictions | The item only has to be viewed or in your possession. |

### Spells and auras

| What | How to get it logged |
| --- | --- |
| Player spells | Must be both acquired and used. |
| Stats, display and effects | Must be used and/or viewed within visible range. |
| Receiving effects | Must be cast on self or on a target by the caster who is sniffing. |
| Damaging effects | Must be cast on self or on a target by the caster who is sniffing. |

### Quests

| What | How to get it logged |
| --- | --- |
| Flags | The quest must be accepted. Accept, abandon and accept again to ensure phasing is captured, if any. |
| Quest rewards | The quest must be accepted and completed at turn in, to ensure special boosted rewards are logged. |
| POI, bread crumbs | The quest must be accepted and in progress. View the map to ensure area POIs are registered. |

### Phasing

For quest, NPC and gameobject phase ids alike: if there is special phasing, take the quest, abandon it and retake it to ensure logging, if possible.

### Transport, map, zone and area

| What | How to get it logged |
| --- | --- |
| Ids | Just be present in the map, zone or area for its id to be logged. |
| Spell id | Be present before, during and/or after the spell effect of the area, whichever applies. Bizmo's Brawlpub is a good example, as you need the brawler invitation consumed to be present in the area. So is the Horde brawler arena, which has a VIP blimp. |

### Calendar and UI

Anything dealing with these must be viewed and interacted with.

### Transmogs

Anything dealing with these must be obtained and viewed from the journal or the transmogrifier.

## Fields that are Sniffed

A column is "sniffed" when the retail server sent its value to the client, so a parsed sniff shows it. These values are not to be changed without a sniff that shows the new value.

The lists below are the fields [WowPacketParser](https://github.com/TrinityCore/WowPacketParser) reads for 3.3.5a and WotLK Classic (3.4.x), limited to the tables and columns that exist in the AzerothCore world database. Primary keys are left out.

{% include note.html content="<code>VerifiedBuild</code> says how far a row is verified. A positive value is the client build of the sniff that validated the row. 0 means the row has not been parsed from a sniff, and -1 is a placeholder until proper data is found. A negative client build means the row was parsed from that build and edited by hand afterwards, so it is no longer plain sniffed data." %}

Texts are sniffed as the server sends them. Tokens such as `$N`, `$R` or `$B` are not filled in, the client does that when it shows the text. A sniffed text that holds the word itself (`troll`) where the database has a token (`$R`) is therefore the value to use.

### Query responses

Static data the client asks for once per entry and keeps in its cache: names, types, template data. It is the same for every player and **never changes at runtime**.

| Table | Sniffed columns |
| --- | --- |
| [creature_template](creature_template) | `name`, `subname`, `IconName`, `type_flags`, `type`, `family`, `rank`, `KillCredit1`, `KillCredit2`, `HealthModifier`, `ManaModifier`, `RacialLeader`, `movementId` |
| [creature_template_model](creature_template_model) | `CreatureDisplayID`. `Probability` is only present in Classic and retail sniffs, 3.3.5 clients do not receive it. |
| [creature_questitem](creature_questitem), [gameobject_questitem](gameobject_questitem) | `ItemId` |
| [gameobject_template](gameobject_template) | `type`, `displayId`, `name`, `IconName`, `castBarCaption`, `unk1`, `size`, `Data0` to `Data23` |
| [item_template](item_template) | Every column except `ScriptName`, `DisenchantID`, `FoodType`, `minMoneyLoot`, `maxMoneyLoot`, `flagsCustom`, `spellppmRate_1` to `spellppmRate_5`. The proc rates are server-side: the item query carries the charges and cooldowns of each spell, but no rate. |
| [quest_template](quest_template) | Every column |
| [quest_poi](quest_poi) | `ObjectiveIndex`, `MapID`, `WorldMapAreaId`, `Floor`, `Priority`, `Flags` |
| [quest_poi_points](quest_poi_points) | `X`, `Y` |
| [page_text](page_text) | `Text`, `NextPageID` |
| [npc_text](npc_text) | `text0_0` to `text7_1`, `lang0` to `lang7`, `Probability0` to `Probability7`, `em0_0` to `em7_5` in a 3.3.5 sniff. WotLK Classic (3.4.x) sends `Probability0` to `Probability7` and the broadcast text ids instead of the texts. |

### Object updates

The state an object had while the sniffer saw it: level, faction, flags, speeds, model, equipment, auras, position. This is **runtime state**. Scripts, auras and combat change it, so one sniff is a snapshot and several captures of an idle spawn are compared.

| Table | Sniffed columns |
| --- | --- |
| [creature_template](creature_template) | `minlevel`, `maxlevel`, `faction`, `npcflag`, `speed_walk`, `speed_run`, `BaseAttackTime`, `RangeAttackTime`, `unit_class`, `unit_flags`, `unit_flags2`, `dynamicflags`, `VehicleId`, `HoverHeight` |
| [creature_template_model](creature_template_model) | `DisplayScale` |
| [creature_model_info](creature_model_info) | `BoundingRadius`, `CombatReach` |
| [creature_equip_template](creature_equip_template) | `ItemID1`, `ItemID2`, `ItemID3` |
| `creature_template_addon`, [creature_addon](creature_addon) | `mount`, `bytes1`, `bytes2`, `emote`, `auras` |
| [gameobject_template_addon](gameobject_template_addon) | `faction`, `flags` |
| [creature](creature) | `id`, `map`, `position_x`, `position_y`, `position_z`, `orientation`, `npcflag`, `unit_flags`, `dynamicflags`, `CreateObject` |
| [gameobject](gameobject) | `id`, `map`, `position_x`, `position_y`, `position_z`, `orientation`, `rotation0` to `rotation3`, `animprogress`, `state` |
| [gameobject_addon](gameobject_addon) | `parent_rotation0` to `parent_rotation3` |

{% include important.html content="WowPacketParser edits some of these values before it writes the SQL: player factions become 35, loot and tap bits and a set of &quot;disallowed&quot; unit flags are cleared, and trainer flags are guessed from the subname. Read flags from the parsed sniff, not from the generated SQL." %}

### Interaction packets

What the server answers when the sniffer talks to, trades with or quests at an NPC. It is only in the sniff if the sniffer did it.

| Table | Sniffed columns |
| --- | --- |
| [creature_text](creature_text) | `Text`, `Type`, `Language`. Nothing else of the row is in the chat packet. |
| [creature_template](creature_template) | `gossip_menu_id` |
| [gossip_menu](gossip_menu) | `MenuID`, `TextID` |
| [gossip_menu_option](gossip_menu_option) | `OptionIcon`, `OptionText`, `BoxCoded`, `BoxMoney`, `BoxText` |
| [points_of_interest](points_of_interest) | `PositionX`, `PositionY`, `Icon`, `Flags`, `Importance`, `Name` |
| [npc_vendor](npc_vendor) | `item`, `slot`, `maxcount`, `ExtendedCost` |
| [trainer](trainer) | `Type`, `Greeting` |
| [trainer_spell](trainer_spell) | `MoneyCost`, `ReqSkillLine`, `ReqSkillRank`, `ReqAbility1` to `ReqAbility3`, `ReqLevel` |
| [quest_details](quest_details) | `Emote1` to `Emote4`, `EmoteDelay1` to `EmoteDelay4` |
| [quest_offer_reward](quest_offer_reward) | `Emote1` to `Emote4`, `EmoteDelay1` to `EmoteDelay4`, `RewardText` |
| [quest_request_items](quest_request_items) | `EmoteOnComplete`, `EmoteOnIncomplete`, `CompletionText` |
| [quest_greeting](quest_greeting) | `GreetEmoteType`, `GreetEmoteDelay`, `Greeting` |

### Other packets

Sent in situations that have nothing to do with talking to an NPC. Each one needs its own situation to end up in the sniff.

| Table | Sniffed columns | How to get it logged |
| --- | --- | --- |
| [playercreateinfo](playercreateinfo) | `map`, `zone`, `position_x`, `position_y`, `position_z` | Taken from the character list, and only for a character flagged as first login. Create a new character of that race and class and start sniffing before you log in with it for the first time. The character list has no facing: the parser writes `orientation` as 0, which is a default and not a sniffed value. |
| [creature_template_spell](creature_template_spell) | `Spell` | The action bar the server sends when you control the creature: a pet, a possessed or charmed creature, or a vehicle. |
| [spell_target_position](spell_target_position) | `MapID`, `PositionX`, `PositionY`, `PositionZ` | The destination of a spell cast, so the spell has to be cast while you are in range to see it. |

### Derived by the parser

WowPacketParser writes these columns, but it builds them from other packets or from the database it is connected to. They are a starting point to check against the parsed sniff, not evidence by themselves.

| Table | Columns | Where the value comes from |
| --- | --- | --- |
| [creature_text](creature_text), [gossip_menu_option](gossip_menu_option) | `BroadcastTextId`, `OptionBroadcastTextID`, `BoxBroadcastTextID` | The parser looks the sniffed text up in [broadcast_text](broadcast_text). The id itself is not in the packet. |
| [npc_text](npc_text) | `BroadcastTextID0` to `BroadcastTextID7` | In a 3.3.5 sniff the parser looks the sniffed texts up in [broadcast_text](broadcast_text). WotLK Classic (3.4.x) is different: its text query response sends these ids and their probabilities, and no texts, so there the ids are packet data. |
| [creature_text](creature_text) | `Emote`, `Sound` | An emote or sound packet of the same creature seen within one second of the text. The emote is a separate packet that usually arrives about 200 ms before the text, so the pairing is a guess. |
| [gossip_menu_option](gossip_menu_option) | `OptionType`, `OptionNpcFlag` | Guessed from the flags of the NPC. |
| [gossip_menu_option](gossip_menu_option) | `ActionMenuID`, `ActionPoiID` | The menu or point of interest that followed the click. |
| [creature](creature), [gameobject](gameobject) | `zoneId`, `areaId`, `phaseMask`, `spawnMask` | The zone, area, phase and difficulty of the sniffing player when the object appeared, not a property the server sent for the object. |
| [creature](creature) | `equipment_id` | An index the parser assigns. |
| [creature_queststarter](creature_queststarter), [creature_questender](creature_questender), [gameobject_queststarter](gameobject_queststarter), [gameobject_questender](gameobject_questender) | All | Built from the quest giver packets. |
| [vehicle_template_accessory](vehicle_template_accessory), [npc_spellclick_spells](npc_spellclick_spells), [waypoint_data](waypoint_data) | All | Built from movement, vehicle and spell packets. |

### Not held back for a sniff

A row whose `VerifiedBuild` is 0 is not backed by a sniff. Improving such a row needs a source, such as Wowhead, but it does not need a sniff. A row with a build number in `VerifiedBuild` holds sniffed data and falls under the rules above.

The `*_locale` tables are not held back for sniffs at all. A sniff of a client in another language would carry the same texts, but those sniffs are not expected to arrive, so translations from Wowhead and translations made by hand are accepted. A reasonable improvement by a native speaker is accepted as well, as long as the row has `VerifiedBuild` 0.

### Not sniffed

WowPacketParser has to fill these columns to produce a row, but the value is a **placeholder or a default**:

| Table | Columns |
| --- | --- |
| [creature](creature) | `guid`, `spawntimesecs`, `wander_distance`, `MovementType`, `currentwaypoint`, `curhealth`, `curmana` |
| [gameobject](gameobject) | `guid`, `spawntimesecs` |
| [creature_addon](creature_addon), `creature_template_addon` | `path_id` |
| [creature_text](creature_text) | `GroupID`, `ID`, `Probability`, `Duration`, `TextRange`, `comment` |
| [npc_vendor](npc_vendor) | `incrtime` |

`speed_swim` and `speed_flight` of [creature_template](creature_template) are a case of their own. An object update carries every movement speed of the creature, swim and flight included, but as the speed it had at that moment. The parser only writes `speed_walk` and `speed_run`. A swim or flight speed read from a sniff has to be turned into the template's multiplier, and checked for effects active at the time, before it is used.

These columns and tables are **server-side** and never part of a sniff:

- [creature_template](creature_template): `AIName`, `ScriptName`, `flags_extra`, `exp`, `dmgschool`, `DamageModifier`, `ArmorModifier`, `ExperienceModifier`, `BaseVariance`, `RangeVariance`, `detection_range`, `lootid`, `pickpocketloot`, `skinloot`, `mingold`, `maxgold`, `RegenHealth`, `CreatureImmunitiesId`, `difficulty_entry_1` to `difficulty_entry_3`.
- Whole tables such as [quest_template_addon](quest_template_addon), [creature_template_movement](creature_template_movement), `creature_movement_override`, the `*_loot_template` tables, [smart_scripts](smart_scripts), [conditions](conditions) and the `spell_*` script and proc tables.
- [broadcast_text](broadcast_text) is client data (DBC/DB2) in later clients. Its content comes from those, not from a 3.3.5 sniff.

<!-- ## How to get access to sniffed data

In the discord server, ping @Sniff-Staff and one of us will get to you.

Don't forget to mention all the details you need so that we easier can find a sniff. For example if you need a sniff from a creature, mention the creature entry and zone. -->
