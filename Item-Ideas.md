### Pack Tactics
- Create an Item (feature).
- Create a DAE on it, with:
  - `Transfer to actor on item equip` checked in the Details tab of the DAE.
  - Effect with: 
    - `key`: `flags.midi-qol.advantage.attack.mwak`
    - `mode`: `Custom`
    - `value`: `findNearby(-1, targetUuid, 5, 0).length > 1`<br>

This will give advantage to melee weapon attacks when there is an ally of the attacker within 5ft of the target.