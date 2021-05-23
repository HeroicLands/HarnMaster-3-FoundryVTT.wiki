There is a new tab in skills, spells, invocations, and psionics named "Macro".  In this tab are two fields: "Type" (either "script" or "chat") and a textarea where you can type in your code.

As part of your script, you will have access to the following variables:
```
actor = the actor who owns your item
token = If you are a token, the token object for your actor
speaker = the chat speaker (needed to output subsequent chat messages)
item = the item where the macro has been defined
rollResult = an object with the following fields:
  title: Chat label for Roll,
  origTarget: Unmodified target value,
  modifier: Modifier added to origTarget value,
  modifiedTarget: Final modified target value,
  rollValue: roll number,
  isSuccess: is roll successful,
  isCritical: is roll critical,
  result: 'MS', 'CS', 'MF', 'CF',
  description: textual description of roll success or failure,
  notes: rendered notes
```
For instance, to get the SI you would access ```item.data.data.skillIndex```

To find out what an object looks like, use ```console.log(item)```

# HarnMasterItem Object Structure
* actor
* data
  * ItemData
    * data - map
      * notes
      * description
      * convocation
      * effectiveMasteryLevel
      * skillIndex
      * level
      * masteryLevel
      * source
    * img
    * name
    * type
