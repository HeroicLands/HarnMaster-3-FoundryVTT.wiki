# Macros

When writing macros for Active Effects, you must understand the data structures under the Active Effects.  Please review the Foundry VTT API documentation for Active Effects:

* [ActiveEffect](https://foundryvtt.com/api/ActiveEffect.html): The top-level Active Effect class.
* [ActiveEffectData](https://foundryvtt.com/api/data.ActiveEffectData.html): The data structure defining an Active Effect.
* [EffectChangeData](https://foundryvtt.com/api/data.EffectChangeData.html): The data structure defining the specific effects (see below).
* [EffectDurationData](https://foundryvtt.com/api/data.EffectDurationData.html): The data structure defining the duration of the Active Effect.

## EffectChangeData Data Structure
This data structure defines what affects to apply.  The `ActiveEffectData` takes an array of these `EffectChangeData` records.  This data structure is composed of three parts (`key`, `value`, `mode`, and optionally `priority`).

### Key
This is the specific field that needs to be modified by the effect.  The following fields are defined:

| Field | Key |
|---|---|
| Melee Attacks | `data.eph.meleeAMLMod` |
| Melee Defenses | `data.eph.meleeDMLMod` |
| Missile Attacks | `data.eph.missileAMLMod` |
| Outnumbered | `data.eph.outnumbered` |
| Weapon Attack ML | `data.eph.itemAMLMod` |
| Weapon Defense ML | `data.eph.itemDMLMod` |
| Communication Skills EML | `data.eph.commSkillsMod` |
| Physical Skills EML | `data.eph.physicalSkillsMod` |
| Combat Skills EML | `data.eph.combatSkillsMod` |
| Craft Skills EML | `data.eph.craftSkillsMod` |
| Ritual Skills EML | `data.eph.ritualSkillsMod` |
| Magic Skills EML | `data.eph.magicSkillsMod` |
| Psionic Talents EML | `data.eph.psionicTalentsMod` |
| Universal Penalty | `data.universalPenalty` |
| Physical Penalty | `data.physicalPenalty` |
| Fatigue | `data.eph.fatigue` |
| Encumbrance | `data.encumbrance` |
| Endurance | `data.endurance` |
| Injury Level | `data.eph.totalInjuryLevels` |
| Move | `data.eph.move` |
| Strength | `data.eph.strength` |
| Stamina | `data.eph.stamina` |
| Dexterity | `data.eph.dexterity` |
| Agility | `data.eph.agility` |
| Eyesight | `data.eph.eyesight` |
| Hearing | `data.eph.hearing` |
| Smell | `data.eph.smell` |
| Voice | `data.eph.voice` |
| Intelligence | `data.eph.intelligence` |
| Will | `data.eph.will` |
| Aura | `data.eph.aura` |
| Morality | `data.eph.morality` |
| Comeliness | `data.eph.comeliness` |

### Mode
This is one of the following values:

| Mode | Value |
|---|---|
| MULTIPLY | 1 |
| ADD | 2 |
| DOWNGRADE | 3 |
| UPGRADE | 4 |
| OVERRIDE | 5 |
