Effects are modifications to an actor's abilities or skill which may be permanent or temporary. Some effects could be turned on for a while but then disabled until the next time they are invoked.

Typical uses for Effects are magic items: artifacts that absorb a certain number of fatigue points, or that improve an actor's attack rolls, defense rolls, or that affect the impact of weapons. Other ways effects can be used include handling steeds (half encumbrance and fatigue when mounted), environmental effects (-20 to all missile attacks due to fog), etc.

Effects are particularly useful when setup to expire at some future point.  For instance, an artifact may reduce fatigue by half while worn (indefinite duration), or a character in combat may become berserk for 5 rounds (+20 to AML for all melee attacks), or a potion might deaden pain of injuries (reducing total injury level by half) for 2 hours.  You can specify these durations, either in game time or in terms of combat rounds/turns.

Ultimately, _all Effects are associated with actors_.  The entity that is affected by the Effect is the actor.  But the Effect may be attached either directly to an actor, or it may be attached to an item (which is then associated with an actor). When an Effect is attached to an item, then when the item is added to an actor, **all Effects from the item are inherited by the actor**.

## Creating Effects
When you create an effect, you also specify its duration.

* **Unspecified** - this effect is active until you specifically disable it

* **Now (Game time)** - this effect is active for a certain number of game seconds/minutes/hours. You will want to also install the add-on module [About Time](https://foundryvtt.com/packages/about-time/) to ensure that game time progresses.

* **Now (Current Combat)** - this effect will be active for a given number of rounds of combat. No separate add-on module is required for this.

Note that when creating an effect on an item, start time has no meaning.  Start time is only meaningful when affecting a character or creature.

### Start Time
When an effect is first inherited by a character or creature from an item, or when the effect is created on a character or creature, the start time begins at that moment.  The effect will continue operating until its duration expires.

In addition, if a disabled effect is re-enabled, the start time will be set to the current time and the effect will begin.

## Effect Modes
For every effect, you can choose an appropriate "mode".  The useful modes are:

* **Add** - Allows you to add or subtract a fixed value from the affected attribute
* **Multiply** - Allows you to multiply (or divide by using a fraction between 0 and 1) the affected attribute
* **Upgrade** - Specify a minimum value; any value less than the specified value will be increased to that value
* **Downgrade** - Specify a maximum value; any value greater than the specified value will be decreased to that value
* **Override** - Indicate a specific value for the affected attribute
* **Custom** - No effect, don't use this

## Available Effects
The following effects are availble:

* **Melee Attack:** This provides a modifier to the AML of all melee attacks.
* **Melee Defense:** This provides a modifier to the DML of all melee defenses.
* **Missile Attack:** This provides a modifier to the AML of all missile attacks.
* **Outnumbered:** The number of opponents attacking the character/creature.
* **Weapon Attack ML:** _Only applicable when applied to a specific weapon_; modifies its AML
* **Weapon Defense ML:** _Only applicable when applied to a specific weapon_; modifies its DML
* **Communication Skills EML:** Modifies the EML of all Communication Skills
* **Physical Skills EML:** Modifies the EML of all Physical Skills
* **Combat Skills EML:** Modifies the EML of all Combat Skills
* **Craft Skills EML:** Modifies the EML of all Craft Skills
* **Ritual Skills EML:** Modifies the EML of all Ritual Skills (All dieties are affected equally)
* **Magic Skills EML:** Modifies the EML of all Magic Skills (All convocations are affected equally)
* **Psionic Talents EML:** Modifies the EML of all Psionic Talents
* **Universal Penalty:** Modifies the Universal Penalty directly
* **Physical Penalty:** Modifies the Physical Penalty directly
* **Fatigue:** Modifies the effective fatigue, or level of physical exhaustion
* **Encumbrance:** Modifies the effective encumbrance, or penalty for carrying heavy loads
* **Endurance:** Modifies the effective endurance, or innate constitution of the character
* **Injury Level:** Modifies the total Injury Level (not the IL of individual injuries)
* **Move:** Modified the effective movement rate
* Effective Ability Scores: Each of the ability scores may be chosen; the effect will modify the effective score
  * **Strength**
  * **Stamina**
  * **Dexterity**
  * **Agility**
  * **Eyesight**
  * **Hearing**
  * **Smell**
  * **Voice**
  * **Intelligence**
  * **Will**
  * **Aura**
  * **Morality**
  * **Comelines**
