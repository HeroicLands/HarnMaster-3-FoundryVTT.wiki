There is a new tab in skills, spells, invocations, and psionics named "Macro".  In this tab are two fields: "Type" (either "script" or "chat") and a textarea where you can type in your code.

Please see [Using Macros] for instructions on the data structures and how to access the arguments passed to the HM Macros.

To find out what an object looks like, use ```console.log(item)```

# Common code snippets
## Basic logging
These commands will log the object parameters to the console (F12) and once in the console, you can expand attributes and explore the objects to find exactly what you need.
```
console.log(actor);
console.log(token);
console.log(speaker);
console.log(item);
console.log(rollResult);
```
## Get the targeted actor
```
const targets = game.user.targets;
if (!targets?.size) {
  ui.notifications.warn(`No targets selected, you must select exactly one target.`);
  return null;
} else if (targets.size > 1) {
  ui.notifications.warn(`${targets} targets selected, you must select exactly one target.`);
}
const targetActor = Array.from(targets)[0].document._actor;
```
## Call a pre-defined macro
```
const macroName = "Spell Fatigue";
const macro = game.macros.find(m => m.name === macroName && m.data.type === 'script' && !m.hasPlayerOwner); 
if (macro) 
  eval(macro.data.command); 
else 
  ui.notifications.warn(`No GM macro named ${macroName} found`);
```
# Sample Macros
## Increase fatigue when casting a spell
You can define this as a macro called 'Spell Fatigue' - other example macros below will use it.
Note that you cannot use the 'execute macro' button because 'rollResult' is only defined when called from the HarnMaster system.
You can adjust this macro to do spell fatigue according to your own house rules. E.g. you can check the spell level with item.level.
```
const rollResult = args[0];
// Override the token if the actor has token data
token = actor?.isToken ? actor.token : token;
speaker = ChatMessage.getSpeaker({ actor: actor, token: token });

switch (rollResult.result) {
  case 'CS':
    fatigue = "0";
    result = "Mage creates a perfect Form that costs no fatigue";
    break;
  case 'MS':
    fatigue = "+1";
    result = "Mage fine-tunes the Form, causing fatigue";
    break;
  case 'MF':
    fatigue = "+1";
    result = "Mage creates a Form but it is not suited for the spell. Aborting the spell costs fatigue";
    break;
  case 'CF':
    fatigue = "+2";
    result = "The Principle is summoned into a faulty Form which could not be repaired. Optionally roll on critical spell failure table.";
    break;
  default:
    fatigue = "0";
    result = `Unknown roll result ${rollResult.result}`;
 }
  
 game.hm3.macros.changeFatigue(fatigue);
 ChatMessage.create({
     user: game.user._id,
     speaker: speaker,
     content: result
 }, {});
```
## Character Sheet - Macro for stumble/fumble/shock
```
const rollResult = args[1];
const rollData = args[2];
const item = args[3];
token = actor?.isToken ? actor.token : null;
speaker = ChatMessage.getSpeaker({actor: actor, token: token});
character = game.user.character;

if (!rollResult.isSuccess) {
    switch (rollResult.type) {
        case "shock":
            if (!token.actor.effects.find(m => m.data.label === "Dead")) {
                const activeEffectData = {
                    label: "Dead",
                    icon: "icons/svg/skull.svg",
                }
                const result = await ActiveEffect.create(activeEffectData, { parent: token.actor});
                result.setFlag("core", "statusId", "dead");
                result.setFlag("core", "overlay", true);
                token.combatant.update({ defeated : true });
            };
            break;
        case "stumble": {
            const ae = token.actor.effects.find(m => m.data.label === "Restrained");
            if (ae) {
                const result = await ae.update({
                    disabled: false,
                    duration: {
                        startTurn: game.combat.data.turn,
                        startRound: game.combat.data.round,
                        rounds: 1
                    }
                });
            } else {
                const activeEffectData = {
                    label: "Restrained",
                    icon: "icons/svg/net.svg",
                    duration: {
                        startTurn: game.combat.data.turn,
                        startRound: game.combat.data.round,
                        rounds: 1
                    }
                }
                const result = await ActiveEffect.create(activeEffectData, { parent: token.actor });
                result.setFlag("core", "statusId", "restrain");
            }
        };
            break;
        case "fumble": {
            const ae = actor.effects.find(m => m.data.label === "Fumble");
            if (ae) {
                const result = await ae.update({
                    disabled: false,
                    duration: {
                        startTurn: game.combat.data.turn,
                        startRound: game.combat.data.round,
                        rounds: 1
                    }
                })
            } else {
                const activeEffectData = {
                    label: "Fumble",
                    icon: "icons/commodities/metal/fragments-sword-steel.webp",
                    duration: {
                        startTurn: game.combat.data.turn,
                        startRound: game.combat.data.round,
                        rounds: 1
                    },
                    changes: []
                }
                const result = await ActiveEffect.create(activeEffectData, { parent: token.actor });
            };
        }
            break;
        default:
            ui.notifications.warn(`Unknown rollResult type ${rollResult.type}`);
            break;
    }
}
```
# Place a template when casting a spell, template size is based on skill index
You can explore the options for making a template by placing a template, making it look how you want, then copying the settings to the [MeasuredTemplateData](https://foundryvtt.com/api/data.MeasuredTemplateData.html)
```
// Fetch standard item macro variables
const rollResult = args[0];
const item = args[1];
token = actor?.isToken ? actor.token : token;
speaker = ChatMessage.getSpeaker({actor: actor, token: token});
character = game.user.character;

// *****************************************************************************
// Deduct fatigue for spell slinger
const macroName = "Spell Fatigue";
const macro = game.macros.find(m => m.name === macroName && m.data.type === 'script' && !m.hasPlayerOwner); 
if (macro) 
  eval(macro.data.command); 
else 
  ui.notifications.warn(`No GM macro named ${macroName} found`);

// *****************************************************************************
// Find the target of the spell - if no target selected, select the caster
const spellName = item.name;
const targets = game.user.targets;
console.log(Array.from(targets)[0])
const targetToken = (targets?.size == 1) ? 
                    Array.from(targets)[0] : 
                    token;
// If successful, set down a template. The width depends on SI
if (rollResult.isSuccess) {
  const width = rollResult.isCritical ? 
                item.data.data.skillIndex*2 : 
                item.data.data.skillIndex;
  const foo = await MeasuredTemplate.create({t: "circle", 
                                             x:targetToken.center.x, 
                                             y:targetToken.center.y, 
                                             distance: width, 
                                             width: 1, 
                                             angle:0}, {temporary: false});
}
```
# Magic Sword spell macro
This is the most complex macro. It does several things
1. checks that you have exactly one token targeted and gets the actor for that token
1. increases the mage's fatigue according to the Spell Fatigue macro
1. Looks for an existing Active Effect on the target named the same as the spell.
1. Either creates a new Active Effect or re-activates an existing Active Effect.
```
// Fetch standard item macro variables
console.log(args);
const rollResult = args[0];
const item = args[1];
token = actor?.isToken ? actor.token : null;
speaker = ChatMessage.getSpeaker({actor: actor, token: token});
character = game.user.character;

// *****************************************************************************
// Find the target of the spell - if no target selected, "abort" the spell
const spellName = rollResult.type.split("-")[1];
const targets = game.user.targets;
if (!targets?.size) {
  ui.notifications.warn(`No targets selected, you must select exactly one target, spell ${spellName} aborted.`);
  return null;
} else if (targets.size > 1) {
  ui.notifications.warn(`${targets} targets selected, you must select exactly one target, spell ${spellName} aborted.`);
}
const targetActor = Array.from(targets)[0].document._actor;

// *****************************************************************************
// We have a target, proceed with the spell mechanics.
// First, increase the spellcaster's fatigue according to the game's rules
const spellFatigue = game.macros.find(m => m.name === "Spell Fatigue" && m.data.type === 'script' && !m.hasPlayerOwner); 
if (spellFatigue) 
  eval(spellFatigue.data.command);
else 
  ui.notifications.warn("No GM macro named 'Spell Fatigue' found")

// *****************************************************************************
// Only proceed if we have a success
if (rollResult.isSuccess) {
  // Either add 5 or 10 to the ML of the target
  let bonus = 5;
  if (rollResult.isCritical) {bonus = 10}
  const changeData = [
        {key: 'data.eph.meleeDMLMod', value: bonus, mode: 2 },
        {key: 'data.eph.meleeAMLMod', value: bonus, mode: 2 }
    ];

  // *****************************************************************************
  // Now find out if this actor already has an Active Effect for this spell.
  const ae = targetActor.effects.find(m => m.data.label === spellName);
  if (ae) {
    // update the current active effect
    const result = await ae.update({disabled: false, 
                                    duration: {startTurn: game.combat.data.turn,
                                    startRound: game.combat.data.round,
                                    rounds: 10},
                                   'changes': changeData});
    if (result) console.log(`Active Effect ${spellName} activated!`);
  } else {
    // create a new Active Effect
    const activeEffectData = {
      label: spellName,
      icon: item.data.img,
      origin: targetActor.uuid,
      duration: {startTurn: game.combat.data.turn,
                 startRound: game.combat.data.round,
                 rounds: 10},
      'changes': changeData
    }
    const result = await ActiveEffect.create(activeEffectData, {parent: targetActor});
    if (result) console.log(`Active Effect ${spellName} created!`);
  }
}
```
# Token Magic FX spell macro
This macro relies on Turn Alert which currently isn't working in 0.8, as well as TokenMagic.
It does three things:
1. Calls a GM-owned macro named 'Spell Fatigue' to increase the mage's fatigue
1. Calls a GM-owned macro named 'Magic Shield' to apply a Token Magic effect on the currently selected token
1. Calls TurnAlert to clear the TokenMagic effect (not working)

```
const spellFatigue = game.macros.find(m => m.name === "Spell Fatigue" && m.data.type === 'script' && !m.hasPlayerOwner); 
if (spellFatigue) eval(spellFatigue.data.command);
if (!spellFatigue) console.log("No GM macro named "Spell Fatigue" found")

if (rollResult.isSuccess) {
  console.log("Creating TokenMagic");
  const magicShield = game.macros.find(m => m.name === "Magic Shield" && m.data.type === 'script' 
&& !m.hasPlayerOwner); 
  if (magicShield) eval(magicShield.data.command);
  if (!magicShield) console.log("No GM macro named "Magic Shield" found")

  console.log("Creating turn alert");
  console.log(game.combat.turns);
// get the turn id of the current combatant
  const turnId = game.combat.turns.find(turn => turn.token._id === token.data._id)._id;
  console.log(`turnId: ${turnId}`);
  const roundNumber = 1;
  const roundAbsolute = false;
  const alertData = {
    round: roundNumber,
    roundAbsolute: roundAbsolute,
    turnId: game.combat.combatant._id,
    macro: "Remove TokenMagic"
  }

  TurnAlert.create(alertData);
}
```