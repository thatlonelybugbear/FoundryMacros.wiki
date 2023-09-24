## Midi does not work with:
Ready Set Roll<br>
Better Rolls for 5e<br>
Roll Groups (somewhat works)<br>
Fast Rolling by Default<br>
Fast Rolls or Quick Rolls<br>
Dice Tooltips<br>
Taragnor's Gm Paranoia<br>
WIRE (Whistler's Item Rolls Extended)<br>
Minimal Roll Enhancements<br>
Retroactive Advantage/Disadvantage<br>
Max Crit<br>
Multiattack 5e<br>
Effective Transferral<br>
Attack Roll Check for Dnd5e<br>
Advanced Spell Effects(non beta version)<br>
Obsidian <br>
Heartbeat <br>

## Concentration conflicts 
_(Only use one, shut the others off):_
 - Midiqol
 - Concentration Notifier Module
 - Combat Utility Belt Concentrator

## The following template modules need to have their <br>settings adjusted to work alongside midi:

 - Spell Template Manager
 - Automated Animations
 - SIFT

***

## Generic helpful bits of information:
- Midi requires Item Macro to have its "Character sheet hooks" feature set to unchecked in order for on use macros to work right.

- When editing owned items(items on actors) active effects beware of duplicating active effects that interfere.  Always check the actors effect tab for rogue ae's or lack of ae's.

- When troubleshooting issues of unknown advantage/disadvantage flags, its useful to turn on Attribution.<br>
Go to `MidiQOL settings => Workflow settings => Misc tab` and in the `Move roll formula to tooltip` choose `Advantage Attribution`:<br>
![image](https://user-images.githubusercontent.com/7237090/235696846-d223338f-ec0c-49f6-9eaa-c7a8486189cc.png)

- Damage resistance and Damage Reduction keys are very commonly confused in midiqol:<br>
**DR** keys are damage reduction, like stones endurance, deflect missiles, and heavy armor master(the keys will have midi in them)<br>
**dr** keys are damage resistance, which is when damage is halved like rage, or evasion.  (the keys will have system in them or data if v9)

- Overtime Effects Cheat Sheet:
https://github.com/MotoMoto1234/Midi-Wiki/wiki/Overtime-Cheat-Sheet

- Legacy Info:
Dfreds CE 4.0+ requires midi 32+ and dae 22+.<br>
Dnd5e 2.0.3 requires legacy versions of midi 24 and dae 14 and times up 10.3.  Any later versions are untested and most likely will have breakages.