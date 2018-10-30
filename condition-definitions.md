# Expressions
*Note: all expressions are case insensitive, Ally, ALLY, ally will all resolve to the same.*

## Unit Expressions (**TargetUnitExpression IInitialExpression (Root)**)
In all cases, whether single (SELF) or multiple (ENEMY) will return a list of units that match the expression.
* **TARGET** the target between two entities. Target may come from a Skill, Event, Attack. 
* **SELF** the owner of this condition.
* **ENEMY** every unit that is not on this unit's team. This does not refer to PC vs NPC.
* **ALLY** every unit on the same unit's team.
* **ALLYNOTSELF** every unit on the same team but the unit itself.
```
TARGET.HP < 30
SELF.HP% = 100%
ENEMY.ATK.AVG > SELF.ATK
```
## Combat Stats (**CombatStatExpression IChainedExpression (Unit)**)
Note: Current implementation for volatile stats needs to be reviewed as current stats are pointing to volatile and that may not be what we want when looking at **ATK**. (Needs Rice review)
* Any CombatStat enum such as HP, ATK, DEF (as we add more)
```
TARGET.HP < 30
SELF.HP% = 100%
ENEMY.ATK.AVG > SELF.ATK
```
## Group Expression (**IChainedExpression**)
Values from a list will be rendered through the group and a single value will be replaced. This is up to the implementation can could potentially not be required to return 1 if needed.
* HIGHEST - highest of a group of native integer type values
* LOWEST - lowest of a group of native integer type values
* AVG - the avg of a group of native integer type values
```
ENEMY.HP%.HIGHEST < 30
ALLY.ATK.AVG > 1000
ANY.ATK.LOWEST > SELF.ATK
```

## Literal Values
* any number as **32** will be rendered as a **IntValue** type
* any number with % behind it will be rendered as a **Percent** type
* any string will (currently) be rendered as **ClassName**, this will expand as we find more cases for string compare.
```
TARGET.HP < 30
SELF.HP% = 100%
ENEMY.CLASS = BARBARIAN
```