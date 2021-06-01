HM3 for Foundry VTT has rich support for extensibility via macros.  Macros are available for individual skills, psionics, spells, and ritual invocations.  You may specify a macro for the character or creature which will be called whenever certain sorts of rolls, such as shock rolls, occur.  These are perfect for when you have a specific action you want to occur for a **particular** item or character.

In addition, you can create "Hook Macros", which are macros that are not specific to a given character or item, but that get called whenever any character or item performs that type of roll.  Hook Macros allow you to create global actions that occur whenever a given type of roll (e.g., a Shock Roll) occurs without having to enter that macro into each character or item.

## The rollResult object
Whenever there is a dice roll, the results of that dice roll are available via the "rollResult" object.  The format of this object is:

| Element | Description |
|---|---|
| `type` | Roll type (see below) |
| `title` | Human readable title for the roll |
| `origTarget` | The original target value for success (before modifier)
| `modifier` | The modifier (if any) to the dice roll |
| `modifiedTarget` | The target value after modifiers applied |
| `rollValue` | The total value that was rolled |
| `isCritical` | Indicates whether the roll was a critical |
| `isSuccess` | Indicates whether the roll succeeded |
| `result` | `CS` (Critical Success), `MS` (Moderate Success), `MF` (Moderate Failure), `CF` (Critical Failure)
| `description` | A textual description of the result |
| `notes` | The rendered notes string after all variables have been evaluated |

# Advanced Macros

While it is possible to do simple actions without detailed knowledge of Foundry VTT, most significant macros require some understanding of the methods and data structures available via Foundry VTT.  For this, it is recommended you review the [Foundry VTT API](https://foundryvtt.com/api/).

In particular, the following are helpful:
* [Actor class](https://foundryvtt.com/api/Actor.html)
* [Item class](https://foundryvtt.com/api/Item.html)
* [ChatMessage class](https://foundryvtt.com/api/ChatMessage.html)
* [Dialog class](https://foundryvtt.com/api/Dialog.html) - In particular, `Dialog.prompt()` and `Dialog.confirm()` are very useful
* `actor.type` provides the type of actor (`character`, `creature`, or `container`)
* `actor.name` provides the name of the actor
* `actor.data.data` contains all of the data associated with the actor, such as ability scores and everything located in the data model from `template.json`
* `item.type` provides the type of item (`skill`, `spell`, `invocation`, `psionic`, `weapongear`, `containergear`, `missilegear`, `armorgear`, `miscgear`, `injury`, `armorlocation`, `trait`)
* `item.name` provides the name of the item
* `item.data.data` contains all of the data associated with the item, such as `effectiveMasteryLevel` and other fields

Going into the details of how to write macros is beyond the scope of this page, but you can find more assistance in writing macros on the Foundry VTT discord.

# Macro Types
There are three basic types of macros:
* Item Macros - These are macros specific to a particular skill, spell, psionic talent, or ritual invocation, and activate when a roll is made.
* Actor Macro - This macro is run whenever a Stumble Roll, Fumble Roll, or Shock Roll occurs on the character or creature where the macro is placed.
* Hook Macros - These macros are run when a particular type of event occurs, such as a Shock Roll (regardless of which character actually performs the roll).  These are useful as "generic" macros for actions you want to occur the same way across all characters or creatures.

## Item Macros
Each skill, psionic talent, spell, and ritual invocation has a "Macro" tab in its detail page.  This tab allows you to enter in a macro that will be run when that item is clicked (e.g., a Skill Roll, or a Spell Roll).  Each macro will have access to a number of variables:

| Variable | Description |
|---|---|
| `args[0]` | A "rollResult" object (see above) |
| `args[1]` | "Roll Data": The information passed to the roll before the roll was performed
| `args[2]` | The item that the roll was made for |
| `actor` | The actor the item belongs to |
| `token` | If the actor is a token on the canvas, this will be non-null |
| `speaker` | The "speaker" object (used for sending chat messages) **NOTE Cautions Below.** |
| `character` | The controlled character |

In order to increase ease of use with these types of macros, you can optionally place the following lines at the top of your Item macros:

    const rollResult = args[0];
    const rollData = args[1];
    const item = args[2];

Then you can refer to `rollResult` and `item` variables instead of having to remember which array index they are in.

**NOTE:** _You should not rely on the `speaker` variable that has been pre-set; it may not represent the correct actor/token._ Instead, it is recommended that you include something like the following in your script if you need access to the speaker:

        speaker = ChatMessage.toSpeaker({actor: actor, token: token});

## Actor Macros
Each actor has a "Macro" tab.  This tab allows you to enter in a macro that will be run when any of a variety of rolls are made; specifically, Shock Roll, Stumble Roll, or Fumble Roll.

| Variable | Description |
|---|---|
| `args[0]` | A "rollResult" object (see above) |
| `args[1]` | "Roll Data": The information passed to the roll before the roll was performed
| `actor` | The actor the roll is happening on |
| `token` | If the actor is a token on the canvas, this will be non-null |
| `speaker` | The "speaker" object (used for sending chat messages). **NOTE Cautions Below.**|
| `character` | The controlled character |

In order to increase ease of use with these types of macros, you can optionally place the following lines at the top of your Actor macro:

    const rollResult = args[0];
    const rollData = args[1];

Then you can refer to the `rollResult` variable instead of having to remember the array index.

**NOTE:** _You should not rely on the `speaker` variable that has been pre-set; it may not represent the correct actor/token._ Instead, it is recommended that you include something like the following in your script if you need access to the speaker:

    speaker = ChatMessage.toSpeaker({actor: actor, token: token});

## Post-roll Hook Macros

Hook macros allow you to specify actions that occur when a particular type of roll occurs, regardless of which actor or item it takes place on.

In order to create a hook macro, create a new macro with the exact name of the hook.  The hooks available and the resulting variables are shown below.

All hook macros include the following variables:
| Variable | Description |
|---|---|
| `actor` | The actor the roll is happening on |
| `token` | If the actor is a token on the canvas, this will be non-null |
| `speaker` | The "speaker" object (used for sending chat messages) |
| `character` | The controlled character |

In addition, hook macros include an `args` variable containing additional information.

| Hook | `args[0]` | `args[1]` | `args[2]` | `args[3]` |
|---|---|---|---|---|
| hm3.onSkillRoll | rollResult | rollData | item |
| hm3.onSpellRoll | rollResult | rollData | item |
| hm3.onInvocationRoll | rollResult | rollData | item |
| hm3.onPsionicsRoll | rollResult | rollData | item |
| hm3.onAbilityRollD6 | rollResult | rollData | |
| hm3.onAbilityRollD100 | rollResult | rollData | |
| hm3.onDamageRoll | rollResult | rollData | |
| hm3.onMissileDamageRoll | rollResult | rollData | |
| hm3.onWeaponAttackRoll | rollResult | rollData | item |
| hm3.onWeaponDefendRoll | rollResult | rollData | item |
| hm3.onMissileAttackRoll | rollResult | rollData | item |
| hm3.onInjuryRoll | rollResult | rollData | |
| hm3.onHealingRoll | rollResult | rollData | item |
| hm3.onDodgeRoll | rollResult | rollData | |
| hm3.onShockRoll | rollResult | rollData | |
| hm3.onStumbleRoll | rollResult | rollData | |
| hm3.onFumbleRoll | rollResult | rollData | |
| hm3.onDamageRoll | rollResult | rollData | |
