![Condition Overview](https://cdn.discordapp.com/attachments/228996535881433089/506624736445595659/unknown.png)

Conditions are broken down into 3 main components:
1. **Expressions**: These represent what is being expressed between each period (.). These are not 100% using reflections from the literal string, but in some cases, we are building up the regex syntax for enums from it. (see the [condition syntax page](./condition-deserialization)).

2. **Operator** The operator is defined only to be a conditional operator at this point. 

3. **Requirement** The requirement operator is to put a grouping condition onto our existing operator. This is to allow us to specify if `Enemy.HP > Self.HP` where there is more than 1 result per expression evaluating. So that if we say `Require > 2 Enemy.HP > Self.HP` would evaluate to requiring more than 2 enemies having HP greater than the self. Where Self would be the owner of the condition.


The object composition of a condition looks like this:
![Condition object comp](https://cdn.discordapp.com/attachments/228996535881433089/506822329813172235/unknown.png)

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
**IExpression** Pertain a `ExpressionResultType` which is an Enum that specifies the type of object its passing around. As opposed to specifying native object types, these are defined so we can make a distinction when we are passing the same object but they should be treated differently. Examples of this would be strings where one set of values could be class names, and another could be environment effects. Another is when we are making a distinction from processing percentages vs actual raw numbers.

The other side effect of this approach is that there did not seem to be any clean way to use generics without digging a hole in which you could not expand to handle different types. To get around this, the signature for both getting the result from the expression as well as passing that object as a parameter to the next in its chain are `object`. Making the implementation a little messy but flexible to meet the concerns. Dealing with this we manage our own type safety by comparing `ExpressionResultTypes` on the final expression of the chain.