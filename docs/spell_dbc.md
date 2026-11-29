# spell\_dbc

[<-Back-to:World](database-world)

**The \`spell\_dbc\` table**

This table has the same columns as Spell.dbc. The core loads it after the DBC file: a row adds a spell that is not in Spell.dbc, for example a serverside spell, or changes the spell with the same [ID](#id).

Every column but [ID](#id) can be NULL. A NULL column keeps the value from the DBC file, so a row that changes a spell from Spell.dbc only needs its ID and the columns it changes. An empty text column also keeps the text from the DBC file. In a row for a new spell there is nothing to keep, so a NULL column reads as 0, or as empty text.

Columns left out of an `INSERT` are NULL. For example, this row sets only the [Attributes](#attributes) of Heroic Strike (Rank 1), and every other column keeps its value from Spell.dbc:

```sql
DELETE FROM `spell_dbc` WHERE `ID` = 78;
INSERT INTO `spell_dbc` (`ID`, `Attributes`) VALUES (78, 327696);
```

**Table Structure**

| Field                                                     | Type         | Attributes | Key | Null | Default | Extra | Comment |
| --------------------------------------------------------- | ------------ | ---------- | --- | ---- | ------- | ----- | ------- |
| [ID](#id)                                                 | INT          |            | PRI | NO   | 0       |       |         |
| [Category](#category)                                     | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [DispelType](#dispeltype)                                 | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [Mechanic](#mechanic)                                     | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [Attributes](#attributes)                                 | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [AttributesEx](#attributesex)                             | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [AttributesEx2](#attributesex2)                           | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [AttributesEx3](#attributesex3)                           | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [AttributesEx4](#attributesex4)                           | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [AttributesEx5](#attributesex5)                           | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [AttributesEx6](#attributesex6)                           | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [AttributesEx7](#attributesex7)                           | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [ShapeshiftMask](#shapeshiftmask)                         | BIGINT       | UNSIGNED   |     | YES  | NULL    |       |         |
| [unk_320_2](#unk320)                                      | INT          |            |     | YES  | NULL    |       |         |
| [ShapeshiftExclude](#shapeshiftexclude)                   | BIGINT       | UNSIGNED   |     | YES  | NULL    |       |         |
| [unk_320_3](#unk320)                                      | INT          |            |     | YES  | NULL    |       |         |
| [Targets](#targets)                                       | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [TargetCreatureType](#targetcreaturetype)                 | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [RequiresSpellFocus](#requiresspellfocus)                 | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [FacingCasterFlags](#facingcasterflags)                   | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [CasterAuraState](#casteraurastate)                       | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [TargetAuraState](#targetaurastate)                       | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [ExcludeCasterAuraState](#excludecasteraurastate)         | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [ExcludeTargetAuraState](#excludetargetaurastate)         | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [CasterAuraSpell](#casterauraspell)                       | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [TargetAuraSpell](#targetauraspell)                       | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [ExcludeCasterAuraSpell](#excludecasterauraspell)         | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [ExcludeTargetAuraSpell](#excludetargetauraspell)         | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [CastingTimeIndex](#castingtimeindex)                     | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [RecoveryTime](#recoverytime)                             | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [CategoryRecoveryTime](#categoryrecoverytime)             | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [InterruptFlags](#interruptflags)                         | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [AuraInterruptFlags](#aurainterruptflags)                 | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [ChannelInterruptFlags](#channelinterruptflags)           | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [ProcTypeMask](#proctypemask)                             | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [ProcChance](#procchance)                                 | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [ProcCharges](#proccharges)                               | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [MaxLevel](#maxlevel)                                     | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [BaseLevel](#baselevel)                                   | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [SpellLevel](#spelllevel)                                 | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [DurationIndex](#durationindex)                           | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [PowerType](#powertype)                                   | INT          |            |     | YES  | NULL    |       |         |
| [ManaCost](#manacost)                                     | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [ManaCostPerLevel](#manacostperlevel)                     | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [ManaPerSecond](#manapersecond)                           | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [ManaPerSecondPerLevel](#manapersecondperlevel)           | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [RangeIndex](#rangeindex)                                 | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [Speed](#speed)                                           | FLOAT        |            |     | YES  | NULL    |       |         |
| [ModalNextSpell](#modalnextspell)                         | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [CumulativeAura](#cumulativeaura)                         | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [Totem_1](#totem)                                         | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [Totem_2](#totem)                                         | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [Reagent_1](#reagent)                                     | INT          |            |     | YES  | NULL    |       |         |
| [Reagent_2](#reagent)                                     | INT          |            |     | YES  | NULL    |       |         |
| [Reagent_3](#reagent)                                     | INT          |            |     | YES  | NULL    |       |         |
| [Reagent_4](#reagent)                                     | INT          |            |     | YES  | NULL    |       |         |
| [Reagent_5](#reagent)                                     | INT          |            |     | YES  | NULL    |       |         |
| [Reagent_6](#reagent)                                     | INT          |            |     | YES  | NULL    |       |         |
| [Reagent_7](#reagent)                                     | INT          |            |     | YES  | NULL    |       |         |
| [Reagent_8](#reagent)                                     | INT          |            |     | YES  | NULL    |       |         |
| [ReagentCount_1](#reagentcount)                           | INT          |            |     | YES  | NULL    |       |         |
| [ReagentCount_2](#reagentcount)                           | INT          |            |     | YES  | NULL    |       |         |
| [ReagentCount_3](#reagentcount)                           | INT          |            |     | YES  | NULL    |       |         |
| [ReagentCount_4](#reagentcount)                           | INT          |            |     | YES  | NULL    |       |         |
| [ReagentCount_5](#reagentcount)                           | INT          |            |     | YES  | NULL    |       |         |
| [ReagentCount_6](#reagentcount)                           | INT          |            |     | YES  | NULL    |       |         |
| [ReagentCount_7](#reagentcount)                           | INT          |            |     | YES  | NULL    |       |         |
| [ReagentCount_8](#reagentcount)                           | INT          |            |     | YES  | NULL    |       |         |
| [EquippedItemClass](#equippeditemclass)                   | INT          |            |     | YES  | NULL    |       |         |
| [EquippedItemSubclass](#equippeditemsubclass)             | INT          |            |     | YES  | NULL    |       |         |
| [EquippedItemInvTypes](#equippediteminvtypes)             | INT          |            |     | YES  | NULL    |       |         |
| [Effect_1](#effect)                                       | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [Effect_2](#effect)                                       | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [Effect_3](#effect)                                       | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [EffectDieSides_1](#effectdiesides)                       | INT          |            |     | YES  | NULL    |       |         |
| [EffectDieSides_2](#effectdiesides)                       | INT          |            |     | YES  | NULL    |       |         |
| [EffectDieSides_3](#effectdiesides)                       | INT          |            |     | YES  | NULL    |       |         |
| [EffectRealPointsPerLevel_1](#effectrealpointsperlevel)   | FLOAT        |            |     | YES  | NULL    |       |         |
| [EffectRealPointsPerLevel_2](#effectrealpointsperlevel)   | FLOAT        |            |     | YES  | NULL    |       |         |
| [EffectRealPointsPerLevel_3](#effectrealpointsperlevel)   | FLOAT        |            |     | YES  | NULL    |       |         |
| [EffectBasePoints_1](#effectbasepoints)                   | INT          |            |     | YES  | NULL    |       |         |
| [EffectBasePoints_2](#effectbasepoints)                   | INT          |            |     | YES  | NULL    |       |         |
| [EffectBasePoints_3](#effectbasepoints)                   | INT          |            |     | YES  | NULL    |       |         |
| [EffectMechanic_1](#effectmechanic)                       | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [EffectMechanic_2](#effectmechanic)                       | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [EffectMechanic_3](#effectmechanic)                       | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [ImplicitTargetA_1](#implicittargeta)                     | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [ImplicitTargetA_2](#implicittargeta)                     | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [ImplicitTargetA_3](#implicittargeta)                     | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [ImplicitTargetB_1](#implicittargetb)                     | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [ImplicitTargetB_2](#implicittargetb)                     | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [ImplicitTargetB_3](#implicittargetb)                     | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [EffectRadiusIndex_1](#effectradiusindex)                 | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [EffectRadiusIndex_2](#effectradiusindex)                 | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [EffectRadiusIndex_3](#effectradiusindex)                 | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [EffectAura_1](#effectaura)                               | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [EffectAura_2](#effectaura)                               | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [EffectAura_3](#effectaura)                               | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [EffectAuraPeriod_1](#effectauraperiod)                   | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [EffectAuraPeriod_2](#effectauraperiod)                   | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [EffectAuraPeriod_3](#effectauraperiod)                   | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [EffectMultipleValue_1](#effectmultiplevalue)             | FLOAT        |            |     | YES  | NULL    |       |         |
| [EffectMultipleValue_2](#effectmultiplevalue)             | FLOAT        |            |     | YES  | NULL    |       |         |
| [EffectMultipleValue_3](#effectmultiplevalue)             | FLOAT        |            |     | YES  | NULL    |       |         |
| [EffectChainTargets_1](#effectchaintargets)               | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [EffectChainTargets_2](#effectchaintargets)               | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [EffectChainTargets_3](#effectchaintargets)               | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [EffectItemType_1](#effectitemtype)                       | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [EffectItemType_2](#effectitemtype)                       | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [EffectItemType_3](#effectitemtype)                       | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [EffectMiscValue_1](#effectmiscvalue)                     | INT          |            |     | YES  | NULL    |       |         |
| [EffectMiscValue_2](#effectmiscvalue)                     | INT          |            |     | YES  | NULL    |       |         |
| [EffectMiscValue_3](#effectmiscvalue)                     | INT          |            |     | YES  | NULL    |       |         |
| [EffectMiscValueB_1](#effectmiscvalueb)                   | INT          |            |     | YES  | NULL    |       |         |
| [EffectMiscValueB_2](#effectmiscvalueb)                   | INT          |            |     | YES  | NULL    |       |         |
| [EffectMiscValueB_3](#effectmiscvalueb)                   | INT          |            |     | YES  | NULL    |       |         |
| [EffectTriggerSpell_1](#effecttriggerspell)               | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [EffectTriggerSpell_2](#effecttriggerspell)               | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [EffectTriggerSpell_3](#effecttriggerspell)               | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [EffectPointsPerCombo_1](#effectpointspercombo)           | FLOAT        |            |     | YES  | NULL    |       |         |
| [EffectPointsPerCombo_2](#effectpointspercombo)           | FLOAT        |            |     | YES  | NULL    |       |         |
| [EffectPointsPerCombo_3](#effectpointspercombo)           | FLOAT        |            |     | YES  | NULL    |       |         |
| [EffectSpellClassMaskA_1](#effectspellclassmaska)         | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [EffectSpellClassMaskA_2](#effectspellclassmaska)         | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [EffectSpellClassMaskA_3](#effectspellclassmaska)         | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [EffectSpellClassMaskB_1](#effectspellclassmaskb)         | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [EffectSpellClassMaskB_2](#effectspellclassmaskb)         | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [EffectSpellClassMaskB_3](#effectspellclassmaskb)         | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [EffectSpellClassMaskC_1](#effectspellclassmaskc)         | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [EffectSpellClassMaskC_2](#effectspellclassmaskc)         | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [EffectSpellClassMaskC_3](#effectspellclassmaskc)         | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [SpellVisualID_1](#spellvisualid)                         | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [SpellVisualID_2](#spellvisualid)                         | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [SpellIconID](#spelliconid)                               | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [ActiveIconID](#activeiconid)                             | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [SpellPriority](#spellpriority)                           | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [Name_Lang_enUS](#namelang)                               | VARCHAR(100) |            |     | YES  | NULL    |       |         |
| [Name_Lang_enGB](#namelang)                               | VARCHAR(100) |            |     | YES  | NULL    |       |         |
| [Name_Lang_koKR](#namelang)                               | VARCHAR(100) |            |     | YES  | NULL    |       |         |
| [Name_Lang_frFR](#namelang)                               | VARCHAR(100) |            |     | YES  | NULL    |       |         |
| [Name_Lang_deDE](#namelang)                               | VARCHAR(100) |            |     | YES  | NULL    |       |         |
| [Name_Lang_enCN](#namelang)                               | VARCHAR(100) |            |     | YES  | NULL    |       |         |
| [Name_Lang_zhCN](#namelang)                               | VARCHAR(100) |            |     | YES  | NULL    |       |         |
| [Name_Lang_enTW](#namelang)                               | VARCHAR(100) |            |     | YES  | NULL    |       |         |
| [Name_Lang_zhTW](#namelang)                               | VARCHAR(100) |            |     | YES  | NULL    |       |         |
| [Name_Lang_esES](#namelang)                               | VARCHAR(100) |            |     | YES  | NULL    |       |         |
| [Name_Lang_esMX](#namelang)                               | VARCHAR(100) |            |     | YES  | NULL    |       |         |
| [Name_Lang_ruRU](#namelang)                               | VARCHAR(100) |            |     | YES  | NULL    |       |         |
| [Name_Lang_ptPT](#namelang)                               | VARCHAR(100) |            |     | YES  | NULL    |       |         |
| [Name_Lang_ptBR](#namelang)                               | VARCHAR(100) |            |     | YES  | NULL    |       |         |
| [Name_Lang_itIT](#namelang)                               | VARCHAR(100) |            |     | YES  | NULL    |       |         |
| [Name_Lang_Unk](#namelang)                                | VARCHAR(100) |            |     | YES  | NULL    |       |         |
| [Name_Lang_Mask](#namelang)                               | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [NameSubtext_Lang_enUS](#namesubtextlang)                 | VARCHAR(100) |            |     | YES  | NULL    |       |         |
| [NameSubtext_Lang_enGB](#namesubtextlang)                 | VARCHAR(100) |            |     | YES  | NULL    |       |         |
| [NameSubtext_Lang_koKR](#namesubtextlang)                 | VARCHAR(100) |            |     | YES  | NULL    |       |         |
| [NameSubtext_Lang_frFR](#namesubtextlang)                 | VARCHAR(100) |            |     | YES  | NULL    |       |         |
| [NameSubtext_Lang_deDE](#namesubtextlang)                 | VARCHAR(100) |            |     | YES  | NULL    |       |         |
| [NameSubtext_Lang_enCN](#namesubtextlang)                 | VARCHAR(100) |            |     | YES  | NULL    |       |         |
| [NameSubtext_Lang_zhCN](#namesubtextlang)                 | VARCHAR(100) |            |     | YES  | NULL    |       |         |
| [NameSubtext_Lang_enTW](#namesubtextlang)                 | VARCHAR(100) |            |     | YES  | NULL    |       |         |
| [NameSubtext_Lang_zhTW](#namesubtextlang)                 | VARCHAR(100) |            |     | YES  | NULL    |       |         |
| [NameSubtext_Lang_esES](#namesubtextlang)                 | VARCHAR(100) |            |     | YES  | NULL    |       |         |
| [NameSubtext_Lang_esMX](#namesubtextlang)                 | VARCHAR(100) |            |     | YES  | NULL    |       |         |
| [NameSubtext_Lang_ruRU](#namesubtextlang)                 | VARCHAR(100) |            |     | YES  | NULL    |       |         |
| [NameSubtext_Lang_ptPT](#namesubtextlang)                 | VARCHAR(100) |            |     | YES  | NULL    |       |         |
| [NameSubtext_Lang_ptBR](#namesubtextlang)                 | VARCHAR(100) |            |     | YES  | NULL    |       |         |
| [NameSubtext_Lang_itIT](#namesubtextlang)                 | VARCHAR(100) |            |     | YES  | NULL    |       |         |
| [NameSubtext_Lang_Unk](#namesubtextlang)                  | VARCHAR(100) |            |     | YES  | NULL    |       |         |
| [NameSubtext_Lang_Mask](#namesubtextlang)                 | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [Description_Lang_enUS](#descriptionlang)                 | TEXT         |            |     | YES  | NULL    |       |         |
| [Description_Lang_enGB](#descriptionlang)                 | TEXT         |            |     | YES  | NULL    |       |         |
| [Description_Lang_koKR](#descriptionlang)                 | TEXT         |            |     | YES  | NULL    |       |         |
| [Description_Lang_frFR](#descriptionlang)                 | TEXT         |            |     | YES  | NULL    |       |         |
| [Description_Lang_deDE](#descriptionlang)                 | TEXT         |            |     | YES  | NULL    |       |         |
| [Description_Lang_enCN](#descriptionlang)                 | TEXT         |            |     | YES  | NULL    |       |         |
| [Description_Lang_zhCN](#descriptionlang)                 | TEXT         |            |     | YES  | NULL    |       |         |
| [Description_Lang_enTW](#descriptionlang)                 | TEXT         |            |     | YES  | NULL    |       |         |
| [Description_Lang_zhTW](#descriptionlang)                 | TEXT         |            |     | YES  | NULL    |       |         |
| [Description_Lang_esES](#descriptionlang)                 | TEXT         |            |     | YES  | NULL    |       |         |
| [Description_Lang_esMX](#descriptionlang)                 | TEXT         |            |     | YES  | NULL    |       |         |
| [Description_Lang_ruRU](#descriptionlang)                 | TEXT         |            |     | YES  | NULL    |       |         |
| [Description_Lang_ptPT](#descriptionlang)                 | TEXT         |            |     | YES  | NULL    |       |         |
| [Description_Lang_ptBR](#descriptionlang)                 | TEXT         |            |     | YES  | NULL    |       |         |
| [Description_Lang_itIT](#descriptionlang)                 | TEXT         |            |     | YES  | NULL    |       |         |
| [Description_Lang_Unk](#descriptionlang)                  | TEXT         |            |     | YES  | NULL    |       |         |
| [Description_Lang_Mask](#descriptionlang)                 | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [AuraDescription_Lang_enUS](#auradescriptionlang)         | VARCHAR(550) |            |     | YES  | NULL    |       |         |
| [AuraDescription_Lang_enGB](#auradescriptionlang)         | VARCHAR(550) |            |     | YES  | NULL    |       |         |
| [AuraDescription_Lang_koKR](#auradescriptionlang)         | VARCHAR(550) |            |     | YES  | NULL    |       |         |
| [AuraDescription_Lang_frFR](#auradescriptionlang)         | VARCHAR(550) |            |     | YES  | NULL    |       |         |
| [AuraDescription_Lang_deDE](#auradescriptionlang)         | VARCHAR(550) |            |     | YES  | NULL    |       |         |
| [AuraDescription_Lang_enCN](#auradescriptionlang)         | VARCHAR(550) |            |     | YES  | NULL    |       |         |
| [AuraDescription_Lang_zhCN](#auradescriptionlang)         | VARCHAR(550) |            |     | YES  | NULL    |       |         |
| [AuraDescription_Lang_enTW](#auradescriptionlang)         | VARCHAR(550) |            |     | YES  | NULL    |       |         |
| [AuraDescription_Lang_zhTW](#auradescriptionlang)         | VARCHAR(550) |            |     | YES  | NULL    |       |         |
| [AuraDescription_Lang_esES](#auradescriptionlang)         | VARCHAR(550) |            |     | YES  | NULL    |       |         |
| [AuraDescription_Lang_esMX](#auradescriptionlang)         | VARCHAR(550) |            |     | YES  | NULL    |       |         |
| [AuraDescription_Lang_ruRU](#auradescriptionlang)         | VARCHAR(550) |            |     | YES  | NULL    |       |         |
| [AuraDescription_Lang_ptPT](#auradescriptionlang)         | VARCHAR(550) |            |     | YES  | NULL    |       |         |
| [AuraDescription_Lang_ptBR](#auradescriptionlang)         | VARCHAR(550) |            |     | YES  | NULL    |       |         |
| [AuraDescription_Lang_itIT](#auradescriptionlang)         | VARCHAR(550) |            |     | YES  | NULL    |       |         |
| [AuraDescription_Lang_Unk](#auradescriptionlang)          | VARCHAR(100) |            |     | YES  | NULL    |       |         |
| [AuraDescription_Lang_Mask](#auradescriptionlang)         | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [ManaCostPct](#manacostpct)                               | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [StartRecoveryCategory](#startrecoverycategory)           | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [StartRecoveryTime](#startrecoverytime)                   | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [MaxTargetLevel](#maxtargetlevel)                         | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [SpellClassSet](#spellclassset)                           | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [SpellClassMask_1](#spellclassmask)                       | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [SpellClassMask_2](#spellclassmask)                       | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [SpellClassMask_3](#spellclassmask)                       | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [MaxTargets](#maxtargets)                                 | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [DefenseType](#defensetype)                               | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [PreventionType](#preventiontype)                         | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [StanceBarOrder](#stancebarorder)                         | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [EffectChainAmplitude_1](#effectchainamplitude)           | FLOAT        |            |     | YES  | NULL    |       |         |
| [EffectChainAmplitude_2](#effectchainamplitude)           | FLOAT        |            |     | YES  | NULL    |       |         |
| [EffectChainAmplitude_3](#effectchainamplitude)           | FLOAT        |            |     | YES  | NULL    |       |         |
| [MinFactionID](#minfactionid)                             | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [MinReputation](#minreputation)                           | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [RequiredAuraVision](#requiredauravision)                 | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [RequiredTotemCategoryID_1](#requiredtotemcategoryid)     | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [RequiredTotemCategoryID_2](#requiredtotemcategoryid)     | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [RequiredAreasID](#requiredareasid)                       | INT          |            |     | YES  | NULL    |       |         |
| [SchoolMask](#schoolmask)                                 | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [RuneCostID](#runecostid)                                 | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [SpellMissileID](#spellmissileid)                         | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [PowerDisplayID](#powerdisplayid)                         | INT          |            |     | YES  | NULL    |       |         |
| [EffectBonusMultiplier_1](#effectbonusmultiplier)         | FLOAT        |            |     | YES  | NULL    |       |         |
| [EffectBonusMultiplier_2](#effectbonusmultiplier)         | FLOAT        |            |     | YES  | NULL    |       |         |
| [EffectBonusMultiplier_3](#effectbonusmultiplier)         | FLOAT        |            |     | YES  | NULL    |       |         |
| [SpellDescriptionVariableID](#spelldescriptionvariableid) | INT          | UNSIGNED   |     | YES  | NULL    |       |         |
| [SpellDifficultyID](#spelldifficultyid)                   | INT          | UNSIGNED   |     | YES  | NULL    |       |         |

**Description of the fields**

Columns that end in `_1`, `_2` or `_3` hold one value per spell effect, and are described together. The core loads the columns that are not marked "Not used by the core", the others only need to be filled in so the row matches the layout of Spell.dbc.

### ID

The ID of the spell. A row with the same ID as a spell in Spell.dbc overrides the columns of that spell that are not NULL. Rows with a negative ID are skipped and logged as an error.

### Category

ID from SpellCategory.dbc. Spells in the same category share a cooldown, see [CategoryRecoveryTime](#categoryrecoverytime).

### DispelType

The dispel type of the spell, which sets what can dispel it. See [Dispel Type](spell-aura-reference#dispel-type).

### Mechanic

The mechanic of the spell, for example stun or root. Used for immunities and diminishing returns. See [Spell Mechanic](spell-aura-reference#spell-mechanic).

### Attributes

Flags from the `SpellAttr0` enum (`SPELL_ATTR0_*`) in `SharedDefines.h`.

### AttributesEx

Flags from the `SpellAttr1` enum (`SPELL_ATTR1_*`) in `SharedDefines.h`.

### AttributesEx2

Flags from the `SpellAttr2` enum (`SPELL_ATTR2_*`) in `SharedDefines.h`.

### AttributesEx3

Flags from the `SpellAttr3` enum (`SPELL_ATTR3_*`) in `SharedDefines.h`.

### AttributesEx4

Flags from the `SpellAttr4` enum (`SPELL_ATTR4_*`) in `SharedDefines.h`.

### AttributesEx5

Flags from the `SpellAttr5` enum (`SPELL_ATTR5_*`) in `SharedDefines.h`.

### AttributesEx6

Flags from the `SpellAttr6` enum (`SPELL_ATTR6_*`) in `SharedDefines.h`.

### AttributesEx7

Flags from the `SpellAttr7` enum (`SPELL_ATTR7_*`) in `SharedDefines.h`.

### ShapeshiftMask

Bitmask of the shapeshift forms the caster must be in to cast the spell. Each form sets the bit `1 << (form - 1)`, with the form IDs from SpellShapeshiftForm.dbc.

### unk\_320

`unk_320_2` and `unk_320_3`. Not used by the core.

### ShapeshiftExclude

Bitmask of the shapeshift forms the caster can not be in to cast the spell. Uses the same bits as [ShapeshiftMask](#shapeshiftmask).

### Targets

Flags for the kinds of targets the spell can be cast on (`TARGET_FLAG_*` in `SpellInfo.h`), for example a unit, an item or a location.

### TargetCreatureType

Bitmask of the creature types the spell can target. Each type sets the bit `1 << (type - 1)`, see [Creature Type](spell-aura-reference#creature-type). 0 means any type.

### RequiresSpellFocus

ID from SpellFocusObject.dbc. The caster must be near a gameobject of this spell focus type, for example an anvil or a forge.

### FacingCasterFlags

If 1, a player caster must face the target to cast the spell.

### CasterAuraState

Aura state (`AURA_STATE_*` in `SharedDefines.h`) the caster must have to cast the spell.

### TargetAuraState

Aura state the target must have.

### ExcludeCasterAuraState

Aura state the caster must not have.

### ExcludeTargetAuraState

Aura state the target must not have.

### CasterAuraSpell

ID of a spell whose aura the caster must have.

### TargetAuraSpell

ID of a spell whose aura the target must have.

### ExcludeCasterAuraSpell

ID of a spell whose aura the caster must not have.

### ExcludeTargetAuraSpell

ID of a spell whose aura the target must not have.

### CastingTimeIndex

ID from SpellCastTimes.dbc, which sets the cast time. 1 is an instant cast.

### RecoveryTime

Cooldown of the spell in milliseconds.

### CategoryRecoveryTime

Cooldown in milliseconds that is started for all spells in the same [Category](#category).

### InterruptFlags

Flags for what interrupts the cast (`SPELL_INTERRUPT_FLAG_*` in `SpellDefines.h`), for example movement or taking damage.

### AuraInterruptFlags

Flags for what removes the aura from the target (`AURA_INTERRUPT_FLAG_*` in `SpellDefines.h`).

### ChannelInterruptFlags

Flags for what interrupts a channeled spell. Uses the same values as [AuraInterruptFlags](#aurainterruptflags).

### ProcTypeMask

Flags for the events that make the aura proc. See [spell\_proc.ProcFlags](spell_proc#procflags).

### ProcChance

Chance in percent that the aura procs.

### ProcCharges

Number of times the aura can proc before it is removed. 0 means no limit.

### MaxLevel

Level after which the spell stops getting stronger from the caster's level.

### BaseLevel

Level the spell's level-based values start from.

### SpellLevel

Level the spell is learned at.

### DurationIndex

ID from SpellDuration.dbc, which sets the duration of the aura.

### PowerType

The power the spell costs. See [Power Type](spell-aura-reference#power-type).

### ManaCost

Flat power cost of the spell.

### ManaCostPerLevel

Power cost added per level of the caster.

### ManaPerSecond

Power drained per second while the spell is channeled.

### ManaPerSecondPerLevel

Power drained per second per level of the caster.

### RangeIndex

ID from SpellRange.dbc, which sets the range of the spell.

### Speed

Travel speed of the spell's missile in yards per second. 0 means the spell hits instantly.

### ModalNextSpell

Not used by the core.

### CumulativeAura

Maximum number of stacks of the aura.

### Totem

`Totem_1` and `Totem_2`. Item IDs of tools the caster must have in their bags to cast the spell.

### Reagent

`Reagent_1` to `Reagent_8`. Item IDs of reagents the spell uses.

### ReagentCount

`ReagentCount_1` to `ReagentCount_8`. Number of each [Reagent](#reagent) the spell uses.

### EquippedItemClass

Item class the caster must have equipped, see [item\_template.class](item_template#class). -1 means no item is needed.

### EquippedItemSubclass

Bitmask of the item subclasses of [EquippedItemClass](#equippeditemclass) that are allowed. Each subclass sets the bit `1 << subclass`.

### EquippedItemInvTypes

Bitmask of the inventory types that are allowed, see [item\_template.InventoryType](item_template#inventorytype). Each type sets the bit `1 << type`.

### Effect

The effect of each of the three spell effects. See [Spell Effects Reference](spell-effects-reference).

### EffectDieSides

Random value added to [EffectBasePoints](#effectbasepoints). The effect's value is between BasePoints + 1 and BasePoints + DieSides.

### EffectRealPointsPerLevel

Value added to the effect per level of the caster above [BaseLevel](#baselevel), up to [MaxLevel](#maxlevel).

### EffectBasePoints

The base value of the effect. The actual value is one higher, see [EffectDieSides](#effectdiesides).

### EffectMechanic

Mechanic of the effect. Overrides the spell's [Mechanic](#mechanic) for this effect.

### ImplicitTargetA

Target type of the effect (`TARGET_*` in `SharedDefines.h`), for example the caster or the selected target.

### ImplicitTargetB

Second target type of the effect, for example the units in an area around the target selected by [ImplicitTargetA](#implicittargeta).

### EffectRadiusIndex

ID from SpellRadius.dbc, which sets the radius of area effects.

### EffectAura

The aura applied by an Apply Aura effect. See [Spell Aura Reference](spell-aura-reference).

### EffectAuraPeriod

Time in milliseconds between the ticks of a periodic aura.

### EffectMultipleValue

Multiplier for effects that convert a value, for example the health gained per point of mana drained.

### EffectChainTargets

Number of targets a chain effect can jump to.

### EffectItemType

Item ID created by a Create Item effect.

### EffectMiscValue

Extra value used by the effect or aura, for example a creature entry or a school mask. See [Spell Effects Reference](spell-effects-reference) and [Spell Aura Reference](spell-aura-reference).

### EffectMiscValueB

Second extra value used by the effect or aura.

### EffectTriggerSpell

ID of a spell the effect triggers.

### EffectPointsPerCombo

Value added to the effect per combo point.

### EffectSpellClassMaskA

First 32 bits of the spell family mask the effect affects. Together with [EffectSpellClassMaskB](#effectspellclassmaskb) and [EffectSpellClassMaskC](#effectspellclassmaskc) it selects the spells of the same [SpellClassSet](#spellclassset) that an aura modifies.

### EffectSpellClassMaskB

Second 32 bits of the spell family mask. See [EffectSpellClassMaskA](#effectspellclassmaska).

### EffectSpellClassMaskC

Third 32 bits of the spell family mask. See [EffectSpellClassMaskA](#effectspellclassmaska).

### SpellVisualID

`SpellVisualID_1` and `SpellVisualID_2`. IDs from SpellVisual.dbc for the visual effects of the spell.

### SpellIconID

ID from SpellIcon.dbc for the icon of the spell.

### ActiveIconID

ID from SpellIcon.dbc for the icon shown while the spell is active.

### SpellPriority

Not used by the core.

### Name\_Lang

`Name_Lang_enUS` to `Name_Lang_Unk`, one column per client locale, and `Name_Lang_Mask`. The name of the spell. The mask is not used by the core.

### NameSubtext\_Lang

`NameSubtext_Lang_enUS` to `NameSubtext_Lang_Unk` and `NameSubtext_Lang_Mask`. The rank text of the spell, for example "Rank 1". The mask is not used by the core.

### Description\_Lang

`Description_Lang_enUS` to `Description_Lang_Unk` and `Description_Lang_Mask`. The description of the spell. Not used by the core.

### AuraDescription\_Lang

`AuraDescription_Lang_enUS` to `AuraDescription_Lang_Unk` and `AuraDescription_Lang_Mask`. The tooltip of the aura. Not used by the core.

### ManaCostPct

Power cost in percent of the caster's base power. Used instead of [ManaCost](#manacost) if set.

### StartRecoveryCategory

Global cooldown category of the spell. 133 is the normal global cooldown.

### StartRecoveryTime

Global cooldown the spell starts, in milliseconds.

### MaxTargetLevel

Highest level a target can have to be affected by the spell. 0 means no limit.

### SpellClassSet

The spell family, usually the class the spell belongs to. See [spell\_proc.SpellFamilyName](spell_proc#spellfamilyname).

### SpellClassMask

`SpellClassMask_1` to `SpellClassMask_3`. The 96 bit spell family mask of the spell. Auras use it together with [SpellClassSet](#spellclassset) to select the spells they modify, see [EffectSpellClassMaskA](#effectspellclassmaska).

### MaxTargets

Maximum number of targets the spell can hit. 0 means no limit.

### DefenseType

| Value | Damage class                  |
| ----- | ----------------------------- |
| 0     | None                          |
| 1     | Magic                         |
| 2     | Melee                         |
| 3     | Ranged                        |

Sets how the spell hits, for example whether it can be dodged or resisted.

### PreventionType

| Value | Prevention type                                   |
| ----- | ------------------------------------------------- |
| 0     | None                                              |
| 1     | Silence. The spell can not be cast while silenced. |
| 2     | Pacify. The spell can not be cast while pacified. |

### StanceBarOrder

Not used by the core.

### EffectChainAmplitude

Multiplier applied to the effect's value each time a chain effect jumps to the next target.

### MinFactionID

Not used by the core.

### MinReputation

Not used by the core.

### RequiredAuraVision

Not used by the core.

### RequiredTotemCategoryID

`RequiredTotemCategoryID_1` and `RequiredTotemCategoryID_2`. IDs from TotemCategory.dbc of tools the caster must have, for example a Blacksmith Hammer.

### RequiredAreasID

ID from AreaGroup.dbc. The spell can only be cast in these areas. 0 means anywhere.

### SchoolMask

The school of the spell. See [School Mask](spell-aura-reference#school-mask).

### RuneCostID

ID from SpellRuneCost.dbc, which sets the rune cost of Death Knight spells.

### SpellMissileID

Not used by the core.

### PowerDisplayID

Not used by the core.

### EffectBonusMultiplier

Multiplier for the bonus the effect gets from spell power or attack power.

### SpellDescriptionVariableID

Not used by the core.

### SpellDifficultyID

Not used by the core. Spell difficulties are set in [spelldifficulty\_dbc](spelldifficulty_dbc).
