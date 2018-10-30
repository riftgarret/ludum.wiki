![Condition Overview](https://cdn.discordapp.com/attachments/228996535881433089/506624736445595659/unknown.png)

Conditions are broken down into 3 main components:
1. **Expressions**: These represent what is being expressed between each period (.). These are not 100% using reflections from the literal string, but in some cases, we are building up the regex syntax for enums from it. (see the [condition syntax page](./condition-deserialization)).

2. **Operator** The operator is defined only to be a conditional operator at this point. 

3. **Requirement** The requirement operator is to put a grouping condition onto our existing operator. This is to allow us to specify if `Enemy.HP > Self.HP` where there is more than 1 result per expression evaluating. So that if we say `Require > 2 Enemy.HP > Self.HP` would evaluate to requiring more than 2 enemies having HP greater than the self. Where Self would be the owner of the condition.

The object composition of a condition looks like this:
![Condition object comp](https://cdn.discordapp.com/attachments/228996535881433089/506822329813172235/unknown.png)

## Where do conditions exist?
Conditions can be applied to the following situations:
* AI Triggers *(when HP < 30, cast heal on self)*
* AI Filters *(TARGET.HP% < 30%, dont allow this entity to be selected for a skill if HP above 30%)*
* Action Targeting Constraint *(HP > 0, Heal spell, only allow targets of HP > 0 to be a valid target, similar to AI Filters)*
* Item Property Triggers *(On DmgEvent.Dmg > 20%, when hp dmg was 20% or more, add crit bonus)*

### Where do the properties exist?
In the end, these conditions are assigned to something that eventually belongs to an Unit. This allows us to be consistent with evaluating the `UnitTargetExpression.SELF`.
* AI triggers and AI Filters both belong the to the enemy AI unit.
* Target constraints, are used when a unit is attempting to target something else, hence the unit owns it.
* Item Properties belong to Equipment, Buffs and Class Perks, all belonging to that unit.

## **IExpression**
An expression is a literal text that can be translated into an `IExpression` interface. An expression contains a way for you to pull that object out of your expression logic to be returned to the `ExpressionResolver` class. A full chain of expressions can be resolved as long as they pertain the previous **ExpressionResultType**.

### **IInitialExpression**
From the root space there is a set of expressions that can be accessed immediately. These are defined as `IInitialExpression` (for lack of a better name). These are defined so that a condition can access these immediately to retrieve an object or provide a single literal value. This is similar to how you would expect to access the DOM globally in javascript without needing to build it yourself from scratch. 

### **IChainedExpression**
Chained expressions are expressions that require a parameter that would be expected to be provided by its previous chain. In the example:
```
TARGET.HP
```
The **Target** is the **IInitialExpression** that provides an **IUnitModel** to the next expression **HP** which is defined as a **CombatStatExpression** which returns the defined stat for that unit. Notice that the HP is not a direct property of the IUnitModel and we use our own implementation of the expression to detect and pull those values.

### **IChainableExpression**
The **IExpression** inherited by All Expressions contains the signature for getting the **IChainnedExpression** via `IChainedExpression ChainedExpression { get; }`. This interface is used to merely expose the setter to distinguish if they should be able to be extended afterwards. For example, literal value expressions such as "45" should not be chained as there is nothing else to apply to the literal value. 

### **IGroupExpression**
In addition to **IExpression, IInitialExpression, IChainedExpression, IChainableExpression** There is also this group version. The goal of the **IGroupExpression** is to indicate that instead of taking a single value expression, this expressions implementation will take an `IEnumerable`. Allowing the expression to handle the group directly in scenarios of finding `min, max, avg`. 

An example of a group expression:
```
ENEMY.HP%.HIGHEST
```
Where **Enemy** will return a list of UnitModels, **HP%** will turn that list of models into HP% for each one and finally **HIGHEST** will take the full list of HP%s and pick the highest value and replace the list with that single item.
![Group Expression Explained](https://cdn.discordapp.com/attachments/228996535881433089/506634608230662144/unknown.png)

### Result type vs return signature
**IExpression** Pertain a `ExpressionResultType` property which is an Enum that specifies the type of object its passing around. As opposed to specifying native object types, these are defined so we can make a distinction when we are passing the same object but they should be treated differently. Examples of this would be strings where one set of values could be class names, and another could be environment effects. Another is when we are making a distinction from processing percentages vs actual raw numbers.

The other side effect of this approach is that there did not seem to be any clean way to use generics without digging a hole in which you could not expand to handle different types. To get around this, the signature for both getting the result from the expression as well as passing that object as a parameter to the next in its chain are `object`. Making the implementation a little messy but flexible to meet the concerns. Dealing with this we manage our own type safety by comparing `ExpressionResultTypes` on the final expression of the chain.

## Operator
Operators in the current implementation are specifically boolean ops such as
```
= (eq)
!= (not eq)
>  (..you should know)
>=
<
<=
```
However when reading the literal condition text, those conditions may be applied more than once depending on the mutation of the expression. For example expressions that can return multiple results could be these from the **TargetUnitExpression**:
```
Enemy (all enemies)
All (all allies, self included)
AllyNotSelf (only allies)
Any (all units on the battle field)
```
When these expressions are resolved they return a list of results that are contained in that expression. However, when reviewing the operator, it is only the final result type and mutation that is compared to the opposite side of the operator. Such that if you did `Ally.HP.Highest > Enemy.HP.Highest` this would technically compare 1 result from either side.

## Requirement
For lack of a better term, this is to define the countability of what the combination of left side values x right side values. If you have 5 results on the left, and 5 results on the right, this means there can be 25 possible compares as each will be present. The requirement specifies how many conditions that are counted should be true for the condition to evaluate to true. the **Any** keyword requires only 1 condition to be true, (however current implementation will still process every combination instead of pruning and exiting early, this can be improved later). If **All** was specified, then every combination must result to true before it could complete. Finally we can pass our own conditional operator to specify how many conditions must be true via `> 3 Ally.HP > Target.HP` requiring more than 3 allies to have more hp than target.

Additional examples are:
```
ANY ENEMY.HP% == 100%
ALL ALLY.ATK > 1000
< 3 ENEMY.HP > ALLY.HP
!= 2 Enemy.HP > Ally.HP
```