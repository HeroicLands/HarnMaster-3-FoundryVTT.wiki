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

## Item Macros
Each skill, psionic talent, spell, and ritual invocation has a "Macro" tab in its detail page.  This tab allows you to enter in a macro that will be run when that item is clicked (e.g., a Skill Roll, or a Spell Roll).  Each macro will have access to a number of variables:

| Variable | Description |
|---|---|
|`args[0]` | A "rollResult" object (see above) |
|`args[1]` | The item that the roll was made for |
| `actor` | The actor the item belongs to |
| `token` | If the actor is a token on the canvas, this will be non-null |
| `speaker` | The "speaker" object (used for sending chat messages) |
| `character` | The controlled character |

In order to increase ease of use with these types of macros, you can optionally place the following lines at the top of your Item macros:

    const rollResult = args[0];
    const item = args[1];

Then you can refer to `rollResult` and `item` variables instead of having to remember which array index they are in.

## Actor Macros
Each actor has a "Macro" tab.  This tab allows you to enter in a macro that will be run when any of a variety of rolls are made; specifically, Shock Roll, Stumble Roll, or Fumble Roll.

| Variable | Description |
|---|---|
|`args[0]` | A "rollResult" object (see above) |
| `actor` | The actor the roll is happening on |
| `token` | If the actor is a token on the canvas, this will be non-null |
| `speaker` | The "speaker" object (used for sending chat messages) |
| `character` | The controlled character |

In order to increase ease of use with these types of macros, you can optionally place the following lines at the top of your Actor macro:

    const rollResult = args[0];

Then you can refer to the `rollResult` variable instead of having to remember the array index.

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
| hm3.onSkillRoll | rollData | rollResult | actor | item |
| hm3.onSpellRoll | rollData | rollResult | actor | item |
| hm3.onInvocationRoll | rollData | rollResult | actor | item |
| hm3.onPsionicsRoll | rollData | rollResult | actor | item |
| hm3.onAbilityRollD6 | rollData | rollResult | actor | |
| hm3.onAbilityRollD100 | rollData | rollResult | actor | |
| hm3.onDamageRoll | rollData | rollResult | actor | |
| hm3.onMissileDamageRoll | rollData | rollResult | actor | |
| hm3.onWeaponAttackRoll | rollData | rollResult | actor | item |
| hm3.onWeaponDefendRoll | rollData | rollResult | actor | item |
| hm3.onMissileAttackRoll | rollData | rollResult | actor | item |
| hm3.onInjuryRoll | rollData | rollResult | actor | |
| hm3.onHealingRoll | rollData | rollResult | actor | item |
| hm3.onDodgeRoll | rollData | rollResult | actor | |
| hm3.onShockRoll | rollData | rollResult | actor | |
| hm3.onStumbleRoll | rollData | rollResult | actor | |
| hm3.onFumbleRoll | rollData | rollResult | actor | |
| hm3.onDamageRoll | rollData | rollResult | actor | |
