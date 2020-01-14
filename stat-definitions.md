These items are defined from a player perspective, and not development perspective.


## Stat Chart and Stat Scaling AKA Requirements and Bonuses
Skills, Weapons and Armor will have a stat chart which defines how its base stats scale with meeting the requirement to use the equipment. Weapon's will scale their attack range and armor will scale their AC. While we are calling this scaling, another way to perceive it is to think about 'meeting a requirement, and going beyond'. The equipment will contain 3 additional properties that define this behavior.

1. **Stat Requirement Number**: This is the requirement to use the item at its desired 100% efficiency.
2. **Stat Requirement Ratings**: This is a subset of Character attributes that are pulled in based on their percentage to sum up and meet the *Stat Requirement Number*.
3. **Stat Overflow Max**: This is a number that is greater than the *Stat Requirement Number* which defines what the max possible % of scaling the *Stat Overflow Value* to on top of the original value.
3. **Stat Overflow Value**: This is a flat number added to the attack / AC based based on % of going passed the *Requirement Number* and distance to the *StatOverflowValue*.

While the UI isnt quite ready, we could present in in a way that on hover it will say, 'Stat Req: 15, Scale: (A) STR, Overflow: 30ac' to the user. What this means is that they need to meet the stat requirements that total up to the item requirement, otherwise we will scale down the original value if they are under the requirement, or they will scale above based on how far over the requirement they are adding a percentage of that overflow value.

Lets take a gauntlet as an example:
```
Gauntlet 20AC, 15AC Scalable, requirement: 20, max: 40, overflow 100ac stat chart: [Str 75%, dex 25%].
```
* Character [20 STR, 0 DEX]: = 15 requirement points, resulting in 15AC from original value (under the requirement)
* Character [40 STR, 0 DEX]: = 30 requirement points, resulting in the distance between 20 and 40 is 50%, which adds 50% of 100ac so 50ac ontop, finalizing in 65 AC.
* Character [40 STR, 40 DEX]: = 40 requirement points, which is the max, providing an additional 100ac, and we would return 115AC

```
Dagger 15 - 25 damage: requirement: 30 points, max 60, overflow 30 ATK, stat chart [100% dex, 100% str]
```
* Character [20 STR, 0 DEX]: = 20 requirement points, resulting in 10-16 from original value (under the requirement)
* Character [40 STR, 0 DEX]: = 40 requirement points, resulting in overflow 33% of 30ATK = 10, so 25 - 35 dmg.
* Character [40 STR, 40 DEX]: = 80 requirement points, which goes beyond the max, but we cap so 45 - 55 dmg.

This would mean we could potentially use str or dex combined to meet the requirement making it an easy item to meet the desired cap and go over. 

### Implementation of Stat Scaling
To keep things simple for implementation, I think we can just define each 'type' of weapon or armor to use the same stat scaling rules for generating except in cases we wish to override.

## Damage Type / Resistances
```
[Slash, Pierce, Crush, Fire, Lightning, Cold]
```

## Skill Definition
Skills should be defined as such:
```
Action Time
Combat Rounds (n turns during execution phase)
Stat adjustments
Stat Map
```

**Combat Rounds**:
```
Execution Time
Operation Type
Operation Params { Weapon1: weaponType: katana, dmgType: Slashing }  (round 2: {weapon2: dmg type: slashing}]
Weapon
```

The skill configuration from weapon params should also be able to extract out the requirements to use it based on weapon needs. 

Example idea:
```
Cross Slash: Attack an opponent with 2 slashing weapons at the same time.
Requirements: Both Weapons slashing, first hit will come from katana.
Stat Scaling: Str, Dex
Slash Damage: 100
```

## Weapon Definition
Weapons have a damage range, weight, weapon type and a Stat scaling chart and a set of 'damage types'. 
Example: 
```
Flame Dagger
3-5 damage 
2 weight. 
requirement 0 DEX, Max = 10, overflow 5 dmg, [100% dex scaling]
Damage Type: [Pierce, Slash, Fire]
```

* `Flame Dagger`: Weapon type: Dagger
* `3-5 damage`: The weapon range
* `2 weight`: Weight which will impact turn speed for char
* `requirement 0 DEX, Max = 10, overflow 5 dmg, [100% dex scaling]`: Stat Chart for damage scaling. This weapon only grows with DEX stat.
* `Damage Type: [Pierce, Slash, Fire]`: These are the available attack types that can be used with skills.

Example: 
```
Mages Staff
3-5 damage 
2 weight. 
requirement 0 DEX, Max = 10, overflow 5 dmg, [100% int, 100% wis scaling]
Damage Type: [Fire, Cold, Lightning]
```

This example shows that this mage staff enables the character to cast fire, lightning and ice spells.

## Armor Defense
Armor will contain a set of AC values that compose the set of defenses being used, Weight, Slot, Type and Stat scaling chart.
* Simple Leather(Type) Chest(Slot), 1 KG (Weight), [Slash: 42, Crush: 40, Pierce, 10, Lightning: 40, Fire: 10, Cold: 10]  AC, [100% dex, 50% str] scaling. 


## Base Stats
(TODO, find base meaningful attributes to put on these)
```
* STR - FIRE, CRUSH resistance,  Equipment load max, 
* CON - COLD, CRUSH, HP increase
* DEX - SLASH, LIGHTNING, 
* AGI - SLASH, PIERCE 
* WIS - COLD, FIRE
* INT - LIGHTNING, PIERCE, 
```

# Fine grain stat attribute categories:
### Damage
* Damage Scale (ie: 20%, Fire Damage Scaling, Weapon Stat Scaling)
* Damage Raw (ie. 34)
* Penetration Scale (15%)
## Defense
* Resistance Scale (ie: 15% less pierce damage, physical resists, all resists)
* Reduction Additive (15 armor, applied after resist)