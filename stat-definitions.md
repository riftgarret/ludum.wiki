These items are defined from a player perspective, and not development perspective.


## Stat Chart and Stat Scaling AKA Requirements and Bonuses
Both Weapons and Armor will have a stat chart which defines how its base stats scale with meeting the requirement to use the equipment. Weapon's will scale their attack range and armor will scale their AC. While we are calling this scaling, another way to perceive it is to think about 'meeting a requirement, and going beyond'. The equipment will contain 3 additional properties that define this behavior.

1. **Stat Requirement Number**: This is the requirement to use the item at its desired 100% efficiency.
2. **Stat Requirement Ratings**: This is a subset of Character attributes that are pulled in based on their percentage to sum up and meet the *Stat Requirement Number*.
3. **Stat Overflow Max**: This is a number that is greater than the *Stat Requirement Number* which defines what the max possible % of scaling the *Stat Overflow Value* to on top of the original value.
3. **Stat Overflow Value**: This is a flat number added to the attack / AC based based on % of going passed the *Requirement Number* and distance to the *StatOverflowValue*.

While the UI isnt quite ready, we could present in in a way that on hover it will say, 'Stat Req: 15, Scale: (A) STR, Overflow: 30ac' to the user. What this means is that they need to meet the stat requirements that total up to the item requirement, otherwise we will scale down the original value if they are under the requirement, or they will scale above based on how far over the requirement they are adding a percentage of that overflow value.

Lets take a gauntlet as an example:
<code>Gauntlet 20AC, 15AC Scalable, requirement: 20, max: 40, overflow 100ac stat chart: [Str 75%, dex 25%].</code>
* Character [20 STR, 0 DEX]: = 15 requirement points, resulting in 15AC from original value (under the requirement)
* Character [40 STR, 0 DEX]: = 30 requirement points, resulting in the distance between 20 and 40 is 50%, which adds 50% of 100ac so 50ac ontop, finalizing in 65 AC.
* Character [40 STR, 40 DEX]: = 40 requirement points, which is the max, providing an additional 100ac, and we would return 115AC

<code>Dagger 15 - 25 damage: requirement: 30 points, max 60, overflow 30 ATK, stat chart [100% dex, 100% str] </code>
* Character [20 STR, 0 DEX]: = 20 requirement points, resulting in 10-16 from original value (under the requirement)
* Character [40 STR, 0 DEX]: = 40 requirement points, resulting in overflow 33% of 30ATK = 10, so 25 - 35 dmg.
* Character [40 STR, 40 DEX]: = 80 requirement points, which goes beyond the max, but we cap so 45 - 55 dmg.

This would mean we could potentially use str or dex combined to meet the requirement making it an easy item to meet the desired cap and go over. 

### Implementation of Stat Scaling
To keep things simple for implementation, I think we can just define each 'type' of weapon or armor to use the same stat scaling rules for generating except in cases we wish to override.

## Damage Type
<code>[Slash, Pierce, Crush, Fire, Lightning, Cold]</code>

## Resistance types:
<code>[Slash, Pierce, Crush | Fire, Lightning, Cold]</code>

## Physical resistance types
<code>[Slash, Pierce, Crush]</code>

## Weapon Damage
Weapons have a damage range, weight, weapon type and a Stat scaling chart. 
* Simplest of weapons: Dagger, 3-5 damage 2 weight. requirement 0 DEX, Max = 10, overflow 5 dmg, [100% dex scaling]

The damage range should be set based on the level of weapon and rarity or importance.
Weapon damage should appear modified once equipped. Each character will be assigned a weapon proficiency table which indicates the damage scale of weapons going from a system of 'POOR: 50% original weapon dmg' to 'S: 200% weapon dmg'. Additionally, weapons will have a STAT scaling tree assigned to them to further improve or decrease damage. These stats will reflect the Characters Base Stats (STR, DEX, AGI, ...). Most items will follow a common flow being, daggers have a higher dex rating than str, and big massive weapons will have a higher str rating than anything else, very Dark Souls-ish.

The Calculated Weapon damage

## Armor Defense
Armor will contain a set of AC values that compose the defenses being used, Weight, Slot, Type and Stat scaling chart.
* Simple Leather(Type) Chest(Slot), 1 KG (Weight), 42 AC, [100% dex, 50% str] scaling. (In this example 

Armor will behave similar to weapons that they

## Base Stats
* STR - 