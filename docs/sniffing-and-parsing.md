---
tableofcontents: 1
---

# Sniffing & Parsing

This guide is to assist in obtaining thorough sniffs with ymir.

This guide is written to assume you are familiar with both setting up and running the ymir sniffer at: [https://github.com/TrinityCore/ymir](https://github.com/TrinityCore/ymir)

{% include warning.html content="ymir (sniffer for Midnight 12.x, Classic 1.15.x, WotLK Classic 3.4.x, MoP Classic 5.5.x and Titan Classic 3.80.x) is no longer being developed. We highly suggest not using any other so-called open-source sniffer: they are most likely a decompilation of ymir." %}

Parsing deals with the translations of sniffs with the tool, Instructions and software at: [https://github.com/TrinityCore/WowPacketParser](https://github.com/TrinityCore/WowPacketParser)

**Disclaimer:** There is no guaranteed safe way to gather sniffs, and you may face an account ban or suspension. Do this only at your own risk of your account and lost invested progress.

## Starting off

Ensure proper version of the sniffer is obtained and running before you start your wow client.

Ensure your wow cache folder is cleared before starting your wow client.

Start the game and login.

## What is sniffed while logging and playing

**At Login:**
Everything from your ACCOUNT information, such as user name, Full name for billing, expansions authorization, bnet friends list, and bshop transactions is logged and registered.

**At Character Creation\Character selection:**
Character names\ class\race variations is logged during sniffing. Realm Information is as well.

**At Game play following realm login:**
Area information is logged that is within visible range. Stuff such as npcs, gameobjects, attack rotations, spells, holiday stuff, phases, various stats, gossips, cutscene triggers, spells, auras, phases, and placements.

**Overall:**
Anything that causes a packet send or received gets logged by the sniffer.

## Obtaining Specifics being logged

### NPCs

**Display id:** Just be in visual range

**Stats:** Visual range.

**Broadcasting random speech:** Ensure you are in visible range.

**Emotes:** Ensure you are in visible range.

**Equipment \ gear load out:** Just be in visual range

**NPC flag:** Visual Range and must be interacted with.

**Gossips:** Must be interacted with, Each gossip option must be clicked on.

**Professions list:** Must be interacted with and view, does not have to be bought.

**Vendor List:** Must be interacted with and view, does not have to be bough.

**Quest Start \ Quest End:** Must be in visible range with the ! Or ? Showing. Best interacted with to ensure proper quest name is showed.

**Loot:** Kill the npc and loot. We get most accurate loot results depending on how many sniffs we get or something like that is more accurate, such as data mining like how wowhead does it, since a single person will never kill a mob a thousand times.

**Spells ID and Effects and Visuals:** Visual range, and if possible, be receiving victim

**Attack Rotation:** Visual Range.

**Scripting:** Visual Range, and \ or interaction.

**Waypoints:** Just be in visual range however you may be required to stalk the npc to ensure accurate points and scripted random scenes are logged.

### Gameobjects:

**Display id:** Just be in visual range

**Gameobject Flag:** Visual Range and must be interacted with.

**Gameobject Gossip:** Must be interacted with, Each gossip option must be clicked on.

**Type:** Just be in visual range if none interactive, if interactive, you will need to click it.

**Gossips:** Must be interacted with, Each gossip option must be clicked on.

**Quest Start \ End:** Must be in visible range with the ! Or ? Showing. Best interacted with to ensure proper quest name is showed.

**Loot:** Must be interacted, if profession related, must have profession to view loot. We get most accurate loot results depending on how many sniffs we get or something like that is more accurate, such as data mining like how wowhead does it, since a single person will never loot a game object a thousand times.

**Scripting:** Visual Range, and \ or interaction.

**Waypoints:** Just be in visual range however you may be required to stalk\ride the transport \ flight path to ensure accurate points and scripted random scenes are logged.

### Pets:

**Same as NPCs with a few exceptions:**

**Abilities:** Must be captured and pet journal viewed.

**Stats:** Must be viewed as they will vary by rarity and zones.

### Mounts:

**Same as NPCs with a few exceptions:**

**Select stats:** Mount must be used to have their stats logged

**Restrictions:** Mount must be used to view restrictions that are allowed or denied or both

### Items:

**Same as Gameobjects with a few exceptions:**

**Quests Start \ In-progressed \ End:** Use the item, and \ or have in possession for quest progression.

**Spell Item:** Item must be used

**Charges:** Item only has to be viewed or in possession

**Restrictions:** Item only has to be viewed or in possessions

### Spells and Auras:

**Player spells:** Must be both acquired and used

**Stats and display and Effects:** Must be used and \ or Viewed with in Visible range.

**Receiving effects:** Must be cast on self or target from the caster who is sniffing.

**Damaging effects:** Must be cast on self or target from the caster who is sniffing.

### Quests:

**Flags:** Quest must be accepted. Accept and abandon and Accept to ensure phasing is captured if any.

**Quest Rewards:** Quest must be accepted and completed at turn in to ensure special boosted is logged.

**POI \ Bread Crumbs:** Quest Must be accepted and in progress. View the Map to ensure area pois are registered.

### Phasing:

**Quest Phase ids:** If special phasing, take and abandon quest and retake to ensure logging. If possible.

**NPC Phase Ids:** If special phasing, take and abandon quest and retake to ensure logging. If possible.

**Gameobject Phase Ids:** If special phasing, take and abandon quest and retake to ensure logging. If possible.

### Transport\Map\Zone\Area:

**Ids:** just be present in the map\zone\id for the id to be logged.

**Spell id:** Must be present before, during, and \ or after spell effect of the area is present. Which every occurrence it may be. (Bizmo Brawl Pub is a good example as you need the brawler invite consumed to be present in the area. Horde Brawler Arena as they have a vip blimp.)

### Calendar\UI:

Anything dealing with these must be viewed and interacted with.

### Transmogs:

Anything dealing with these must be obtained and viewed from the journal or transmongifer.

## Fields that are Sniffed

A column is "sniffed" when the retail server sent its value to the client, so a parsed sniff shows it. These values
are not to be changed without a sniff that shows the new value.

The lists below are the fields [WowPacketParser](https://github.com/TrinityCore/WowPacketParser) reads for 3.3.5a and
WotLK Classic (3.4.x), limited to the tables and columns that exist in the AzerothCore world database.

### How a value reaches the sniff

| Source | What it gives | Tables |
| --- | --- | --- |
| Query responses (the client cache, WDB) | Static data the client asks for once: names, types, template data. The same for every player, never changed at runtime. | `creature_template` (name, type, rank, family, modifiers), `gameobject_template`, `item_template`, `quest_template`, `page_text`, `npc_text`, `quest_poi`, `*_locale` |
| Object updates (`SMSG_UPDATE_OBJECT`) | The state an object had when the sniffer saw it: level, faction, flags, speeds, model, equipment, auras, position. Can differ per spawn and change at runtime, so several sniffs are compared. | `creature_template` (level, faction, flags, speeds), `creature_template_addon`, `creature_addon`, `creature_model_info`, `creature_equip_template`, `gameobject_template_addon`, `creature`, `gameobject`, `gameobject_addon` |
| Interaction packets | What the server answers when the sniffer talks to, trades with or quests at an NPC. Only present if the sniffer did it. | `gossip_menu`, `gossip_menu_option` (icon, texts, box), `points_of_interest`, `npc_vendor`, `npc_trainer`, `trainer`, `trainer_spell`, `quest_details`, `quest_offer_reward`, `quest_request_items`, `quest_greeting`, `creature_text` (text, type, language) |
| Derived by the parser | Built by WowPacketParser from several packets, a best guess to verify by hand. | `creature_queststarter`, `creature_questender`, `gameobject_queststarter`, `gameobject_questender`, `vehicle_template_accessory`, `npc_spellclick_spells`, waypoints |

### Sniffed columns per table

Primary keys are left out.

| Table | Columns |
| --- | --- |
| `broadcast_text` | `LanguageID`, `MaleText`, `FemaleText`, `EmoteID1`, `EmoteID2`, `EmoteID3`, `EmoteDelay1`, `EmoteDelay2`, `EmoteDelay3`, `SoundEntriesId`, `EmotesID`, `Flags`, `VerifiedBuild` |
| `broadcast_text_locale` | `MaleText`, `FemaleText`, `VerifiedBuild` |
| `creature` | `id`, `map`, `position_x`, `position_y`, `position_z`, `orientation`, `npcflag`, `unit_flags`, `dynamicflags`, `VerifiedBuild`, `CreateObject` |
| `creature_addon` | `mount`, `bytes1`, `bytes2`, `emote`, `auras` |
| `creature_equip_template` | `ItemID1`, `ItemID2`, `ItemID3`, `VerifiedBuild` |
| `creature_model_info` | `BoundingRadius`, `CombatReach`, `VerifiedBuild` |
| `creature_questitem` | `ItemId`, `VerifiedBuild` |
| `creature_template` | `KillCredit1`, `KillCredit2`, `name`, `subname`, `IconName`, `gossip_menu_id`, `minlevel`, `maxlevel`, `faction`, `npcflag`, `speed_walk`, `speed_run`, `rank`, `BaseAttackTime`, `RangeAttackTime`, `unit_class`, `unit_flags`, `unit_flags2`, `dynamicflags`, `family`, `type`, `type_flags`, `VehicleId`, `HoverHeight`, `HealthModifier`, `ManaModifier`, `RacialLeader`, `movementId`, `VerifiedBuild` |
| `creature_template_addon` | `mount`, `bytes1`, `bytes2`, `emote`, `auras` |
| `creature_template_locale` | `Name`, `Title`, `VerifiedBuild` |
| `creature_template_model` | `CreatureDisplayID`, `DisplayScale`, `Probability`, `VerifiedBuild` |
| `creature_template_spell` | `Spell`, `VerifiedBuild` |
| `creature_text` | `Text`, `Type`, `Language` |
| `gameobject` | `id`, `map`, `position_x`, `position_y`, `position_z`, `orientation`, `rotation0`, `rotation1`, `rotation2`, `rotation3`, `animprogress`, `state`, `VerifiedBuild` |
| `gameobject_addon` | `parent_rotation0`, `parent_rotation1`, `parent_rotation2`, `parent_rotation3` |
| `gameobject_questitem` | `ItemId`, `VerifiedBuild` |
| `gameobject_template` | `type`, `displayId`, `name`, `IconName`, `castBarCaption`, `unk1`, `size`, `Data0`-`Data23`, `VerifiedBuild` |
| `gameobject_template_addon` | `faction`, `flags` |
| `gameobject_template_locale` | `name`, `castBarCaption`, `VerifiedBuild` |
| `gossip_menu_option` | `OptionIcon`, `OptionText`, `BoxCoded`, `BoxMoney`, `BoxText`, `VerifiedBuild` |
| `item_template` | every column except `entry`, `ScriptName`, `DisenchantID`, `FoodType`, `minMoneyLoot`, `maxMoneyLoot`, `flagsCustom` |
| `item_template_locale` | `Name`, `Description`, `VerifiedBuild` |
| `npc_text` | `text0_0`-`text7_1`, `lang0-7`, `Probability0-7`, `em0_0`-`em7_5`, `VerifiedBuild` |
| `npc_trainer` | `MoneyCost`, `ReqSkillLine`, `ReqSkillRank`, `ReqLevel` |
| `npc_vendor` | `slot`, `maxcount`, `ExtendedCost`, `VerifiedBuild` |
| `page_text` | `Text`, `NextPageID`, `VerifiedBuild` |
| `page_text_locale` | `Text`, `VerifiedBuild` |
| `playercreateinfo` | `map`, `zone`, `position_x`, `position_y`, `position_z`, `orientation` |
| `points_of_interest` | `PositionX`, `PositionY`, `Icon`, `Flags`, `Importance`, `Name` |
| `quest_details` | `Emote1`, `Emote2`, `Emote3`, `Emote4`, `EmoteDelay1`, `EmoteDelay2`, `EmoteDelay3`, `EmoteDelay4`, `VerifiedBuild` |
| `quest_greeting` | `GreetEmoteType`, `GreetEmoteDelay`, `Greeting`, `VerifiedBuild` |
| `quest_greeting_locale` | `Greeting`, `VerifiedBuild` |
| `quest_offer_reward` | `Emote1`, `Emote2`, `Emote3`, `Emote4`, `EmoteDelay1`, `EmoteDelay2`, `EmoteDelay3`, `EmoteDelay4`, `RewardText`, `VerifiedBuild` |
| `quest_offer_reward_locale` | `RewardText`, `VerifiedBuild` |
| `quest_poi` | `ObjectiveIndex`, `MapID`, `WorldMapAreaId`, `Floor`, `Priority`, `Flags`, `VerifiedBuild` |
| `quest_poi_points` | `X`, `Y`, `VerifiedBuild` |
| `quest_request_items` | `EmoteOnComplete`, `EmoteOnIncomplete`, `CompletionText`, `VerifiedBuild` |
| `quest_request_items_locale` | `CompletionText`, `VerifiedBuild` |
| `quest_template` | every column except `ID` |
| `quest_template_locale` | `Title`, `Details`, `Objectives`, `EndText`, `CompletedText`, `ObjectiveText1`, `ObjectiveText2`, `ObjectiveText3`, `ObjectiveText4`, `VerifiedBuild` |
| `spell_target_position` | `MapID`, `PositionX`, `PositionY`, `PositionZ`, `VerifiedBuild` |
| `trainer` | `Type`, `Greeting`, `VerifiedBuild` |
| `trainer_spell` | `MoneyCost`, `ReqSkillLine`, `ReqSkillRank`, `ReqAbility1`, `ReqAbility2`, `ReqAbility3`, `ReqLevel`, `VerifiedBuild` |

### Derived by the parser, not sent as such

WowPacketParser writes these columns, but it builds them from other packets or from the database it is connected
to. They are a starting point to check against the parsed sniff, not evidence by themselves.

- Broadcast text ids (`creature_text.BroadcastTextId`, `gossip_menu_option.OptionBroadcastTextID` and
  `BoxBroadcastTextID`, `npc_text.BroadcastTextID0-7`): the parser looks the sniffed text up in `broadcast_text`.
  The id itself is not in the chat packet.
- `creature_text` `Emote` and `Sound`: the chat packet carries only the text, its type and its language. The parser
  attaches an `SMSG_EMOTE` or `SMSG_PLAY_SOUND` of the same creature seen within one second of the text. The emote is
  a separate packet that usually arrives about 200 ms before the text.
- `creature_text` `GroupID` and `ID` are written as `@GROUP_ID+n` / `@ID+` placeholders, `Probability` is always 100.
- `gossip_menu_option` `OptionType` and `OptionNpcFlag` are guessed from the NPC's flags, `ActionMenuID` and
  `ActionPoiID` come from the menu or point of interest that followed the click.
- `creature` and `gameobject` `zoneId`, `areaId`, `phaseMask` and `spawnMask`: the zone, area, phase and difficulty
  of the sniffing player when the object appeared, not a property the server sent for the object.
- `creature_template` runtime fields are edited before they are written: player factions become 35, loot and tap
  bits and a set of "disallowed" unit flags are cleared, trainer flags are guessed from the subname.

### Written by the parser but not sniffed

WowPacketParser has to fill these columns to produce a row, but the value is a default or an estimate:

- `creature`: `guid`, `spawntimesecs`, `wander_distance`, `MovementType`, `currentwaypoint`, `curhealth`, `curmana`.
- `gameobject`: `guid`, `spawntimesecs`.
- `creature_addon`, `creature_template_addon`: `path_id`.
- `creature_text`: `GroupID`, `ID`, `Probability`, `Duration`, `TextRange`, `comment`.
- `npc_vendor`: `incrtime`.

### Never sniffed (server-side)

`AIName`, `ScriptName`, `flags_extra`, `exp`, `dmgschool`, `DamageModifier`, `ArmorModifier`, `ExperienceModifier`,
`BaseVariance`, `RangeVariance`, `speed_swim`, `speed_flight`, `detection_range`, `lootid`, `pickpocketloot`,
`skinloot`, `mingold`, `maxgold`, `RegenHealth`, `CreatureImmunitiesId`, `difficulty_entry_*`, and whole tables such
as `quest_template_addon`, `creature_template_movement`, `creature_movement_override`, `*_loot_template`,
`smart_scripts`, `conditions`, `spell_*` script and proc tables.

### Notes

- `VerifiedBuild` holds the client build of the sniff that validated the row. 0 means the row is not sniff-backed.
- `creature_template_model.Probability` is only present in Classic and retail sniffs, 3.3.5 clients do not receive it.
- `broadcast_text` is client data (DBC/DB2) in later clients, its content comes from those, not from a 3.3.5 sniff.

## Where to send sniffs

To contribute to AzerothCore with sniffs, upload the pkt file to [https://forms.gle/Y1Ka3wy11egTmF5y8](https://forms.gle/Y1Ka3wy11egTmF5y8).

{% include warning.html content="Do not sell or publically post your pkt file as it contains highly sensitive information identifying the sniffing account used, from ip address, billing name, friends list, and various other personal information you do not want to have released on the internet." %}

<!-- ## How to get access to sniffed data

In the discord server, ping @Sniff-Staff and one of us will get to you.

Don't forget to mention all the details you need so that we easier can find a sniff. For example if you need a sniff from a creature, mention the creature entry and zone. -->
