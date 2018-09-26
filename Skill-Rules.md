## Overview
Battle skills contain a property called **TargetingRule** which defines what the skill can target if the conditions are met.
There are 3 properties defining a TargetingRule:

* **TargetingType**: This refers to what what should be selected. Examples of targeting could be: **SINGLE** for single target, PC or enemy, **SELF**, that only allows to target self or even **ENEMY_ALL** which would hit all enemies. 
* **InitialTarget**: The initial target type to be selected when this is used as a PC skill. (Note: this doesnt currently look used in existing implementation)
* **TargetConditions**: This is an array of assigned **TargetConditionSO** (Scripted Objects) which define the conditions that must be met for this skill to be valid.

## TargetConditionSO
The **TargetConditionSO** is a abstract class scripted object. The goal is to define individual implementation for each Scripted object as part of their override of the `IsValidTarget(BattleEntity entity)`. A current example of this would be the **TargetLifeConditionSO**. This class contains a boolean flag that says `isAlive` in which the Validation logic of instance could define whether or not the condition was 'target must be alive' as a requirement. Or to the contrary, 'Target must be dead' in order to cast revive.

## TargetingType
Target type is currently defined as one of many unit selection types. It can be:
```
        SELF,
        ALL,
        SINGLE,
        ROW,
        SELF_ROW
```
In which any would define how the skill would be executed. It also is used as in combination of the **TargetingConditions** to filter out possible target names, groups or to even show that there is no valid target at all.