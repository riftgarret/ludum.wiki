## Overview
From early design, we wanted to be able to capture how damage or healing was captured so that we can explain each node to user. The current way this is calculated is through a node base system in which it explores the tree of equipment, skills, character stats to retrieve those values.

I would like to request we can adjust and refine this process so that it is formula based. Again Im going to ask to remove the multiplicative requirement to make this a bit simpler to achieve.

Using HPs as an example, I would to define HPs as such (see [this issue for details](https://github.com/riftgarret/ludum/issues/18)):
```
LEVEL * (HP_SCALE + CON_FORMULA) + HP_BUFF 
```

## StatFormula class

To accomplish this, I think we should expand our implementation of how stats are calculated so that we can define a class that does the work of calculating. This would allow the unit to provide both the formula and value:
```
StatFormula IUnitModel.Formula[CombatFormula.HP]
int IUnitModel.FormulaValue[CombatFormula.HP]
```

A **StatFormula** should represent an algorithm for calculating this value.  To meet the expectation of what we want to accomplish for presenting data to the user in both a chat history and on status screens, we should have the ability to take a snapshot that returns a readable value as before. 

Requirements:
* Raw Input: `"[Level] * ([HP_SCALE] + <CON_FORMULA>) + [HP_BUFF]"`
* Program Input: `IFormulaExpression`

Interface and class definition diagram:
![Class diagram](https://cdn.discordapp.com/attachments/228996535881433089/512015627750473730/UML_diagram_1.jpg)

The goal and challenge here is to represent a math formula thats based off something we can define in a literal string so that its structure can be interpreted both for making the calculation, but as well as preserving the values at a tier system.

* **IFormulaExpression<T>** is generic so that we can define what is passed to the formula. This is designed so that it can live in Davfalcon, and we will implement the extended versions of Stat and Formula implementations so that we can access and reference the IUnitModel which will be the generic **<T>** clause.
* **SnapshotValue** This represents a modified stat value. The name would be represented by its source, such that if it came from equipment, the name would be that weapon or equipment. If it came froma buff, that value would be the buff name. The stat enum represents its modifier. Value is its raw value (only additive)
* **Flatten(Set<SnapshotValue>)** should be a recursive method that walks through each node and only adds unique values. Its possible that a formula may use the 'CON' CombatStat twice, we will want to make sure we dont add it twice becauise we are trying to show all the unique values to be brought together and be presented to the user using some sort of LINQ queries to parse out what we want to show. 

### Notes
* https://sourcemaking.com/design_patterns/interpreter
* https://en.wikipedia.org/wiki/Shunting-yard_algorithm
