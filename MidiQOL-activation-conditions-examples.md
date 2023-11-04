## Setting up.
To use them, first of all you will need to go to `MidiQOL settings -> Workflow Settings -> Workflow tab` and navigate to the bottom.<br>
Change accordingly:<br>
![image](https://user-images.githubusercontent.com/7237090/223534292-5ed56f62-3c60-491e-9977-01e1840377fe.png)<br>

***

## For source **Actor**
### **From Actor5e#rollData**
Select a token on a scene, open console (F12 on Windows or Cmd + Option + J on Mac) and type: <br>
`_token.actor.getRollData()`<br>
Everything that can be found in the returned values, can be accessed directly by Activation Conditions.

```js
abilities.str.value >= 22
//true if strength value is higher than or equal to 22
```
```js
attributes.hp.value < attributes.hp.max/2
//true if current hp is lower than 1/2 max
```

***

**Something of note** _is that MidiQOL adds `effects` and `flags` in the rollData, so you can use something like_
### **Effects**
```js
effects.some(eff=>eff.label==="Fighting Style: Defense") //v10
!!effects.getName("Fighting Style: Defense")             //v11
//this returns true if the actor has an AE named Fighting Style: Defense.
```
### **Flags**
```js
flags["tidy5e-sheet"].eyes === "Green"
//this one checks if the actor has a flag under tidy-5e sheet scope for eyes entry being Green :D
```

***
## For target **Actor**
### **Target Actor5e#rollData**
```js
["dragon"].includes(raceOrType)
//true if the target is a Dragon. Use it with an Other Formula damage (eg 1d6[radiant]
// for the easiest way to add extra damage against a specific type of creature.

//can include more that one ["undead","construct"].includes(raceOrType)
```
```js
target.attributes.hp.value !== target.attributes.hp.max 
//true if current hp is not equal to max hp.
```
```js
target.effects.some(eff=>eff.getFlag("core","statusId") === CONFIG.statusEffects.find(eff=>eff.label === CONFIG.DND5E.conditionTypes.blinded).id) 
//true if the target has the Blinded Status Effect, no matter which module you use to set it up. ~ I think it should work :D 
```
```js
target.traits.ci.value.has('poisoned')
//true if the target has Condition Immunity against being Poisoned
```

***
###  A slightly different check instead of `raceOrType`
```js
 target.details.type?.value === "undead" || target.details.race.toLocaleLowerCase().includes("undead")
//first for NPCs and second for PCs
```