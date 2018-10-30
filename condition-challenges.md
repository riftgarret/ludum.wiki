## Overview
As of 10/29/18 the implementation of the condition is a little bit more mature than the prototype. In this prototype phase there are a few challenges that were put to the side that could use another pass to find a more elegant solution or something more efficient than whats currently being done.

## Expressions
### Initial expressions
Initial expressions were meant to be able to access from the root scope of the condition. These expressions are to provide a starting point to find values or chain as necessary. The challenge here is to assume that the expressions we define can be accessed universally regardless of where the condition is assigned. Either we need to provide the same root access, or we need to have either fallback logic or some sort of validation checking so we, as developers do not introduce impossible expressions that cannot be processed. 

* **TargetUnitExpression** the **TARGET** which may not actually exist in scope. It could be a **MoveAction** or a **DeathEvent**. Its possible in these scenarios that even the **SELF** Expression should be allocated as the **TARGET** to satisfy this constraint.


## Parsing
### Expressions
Current implementation of parsing is we look at the first expression, attempt to parse it with a finite set of values that belong to **IInitialExpression**. Otherwise we will attempt to look at every other expression via regex to figure out what expression should be processed. The problem with this flow is that the regex can get quite complicated and it would be better if we could reduce our query of what expression is available by looking at the previous expression. This should be considered as a TOOD.