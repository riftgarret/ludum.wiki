![Combat execution workflow](https://cdn.discordapp.com/attachments/228996535881433089/494705472163545135/unknown.png)

# Overview
1. (up flow) DeltaTime is calculated from Unity's `Update()` script and passed up through to the **BattleEntity**
2. `IF ACTION.PHASE == EXECUTE` and we trigger a round of combat from the **[BattleActionSkill]** execution method it will generate a **[ICombatOperation]**. One challenge in this app is how we can define unique skills to create unique calculated methods and behavior. 
3. (down flow) Starting from the **IBattleAction** an **[ICombatOperation]** event will be passed through the chain down to the **[BattlePresenter]**.
4. (up flow) The **[ICombatOperation]** is then passed to the **[CombatOperationExecutor]** whose responsibility is to execute that operation, apply damages, buffs, any world effects. When the operation is executed, it will generate a list of events that should be captured by the executor and processed later.
5. (down flow) Emitting the processed events. This process may need some thought. The original goal was to be able to capture both each action that can be placed into a Text log like in Paradox games, as seen here: 
![Pillars Combat Text Log](https://cdn.discordapp.com/attachments/228996535881433089/494708295236452363/unknown.png). 

## Combat Events
The intention of ICombatEvents is to allow other subsystems to notify and react properly when an event happened. Such as **Character Crit, Character Dodged, Character Died, Party Died**. Additionally it would be used for a achievement system for like 'party times crit', 'character times crit', etc. Currently nobody else is listening to these events as all _Resolution_ of combat events happen at moment of Execute.

# **[CombatOperation]**
The CombatOperation has probably the most complex logic of this process. The goal of the CombatOperation was to create a set of **Nodes** that each represent portion of the _calculation_ that would be captured and stored as its own data structure for future use. One challenge of this was that we cannot point back to live references of the existing **[BattleEntity]** because those stats might chance after the fact that the combat has happened. So during the **CombatOperation** creation stage, we capture all stats that would be used for that moment in time. Meaning, when the CombatOperation creates its internal structure of what is to be executed, it should take an snapshot of all stats and results to appear.

## Desired input output
### Input
* Skill (attack, fireball, raise dead)
* Source BattleEntity (who is using skill)
* Destination BattleEntity (who is getting hit by it), perhaps even multiple targets

### Output
* Snapshot of all stats at moment of creation. This should reference equipment, buffs, position or anything that could potentially be volatile in the battle should be captured. 
* Results of combat operations that can be captured together with snapshot of stats. Example would be like, 'if hit, we want to know how HIT was calculated. If dmg, show damage calculation. If there was a chance for a debuff to land, we should show that calculation on hit. If the debuff had some sort of other attribute, we should show that.
* Output involving multiple targets, such as heal all, or meteor that hits the whole board should be included in this calculation even if the random variation will be different for each destination result.


## Current implementation
![CombatOperation components](https://cdn.discordapp.com/attachments/228996535881433089/494767664317726722/unknown.png)
The current implementation is very deep and probably could be replaced entirely with a better system. Most of these classes were made during prototype phase and not all requirements were met.

### **[ICombatLogic]**
This interface is to encapsulate the calculation of its underlying implementation such that it can be executed and events generated from these logic portions. In a way its kind of like instead of saying just computing a calculation, we are creating a virtual calculator where we can retain the state of the original calculation, such that its not just `x = a + b`, but `eval => (a +b)` such that it can be executed later.
```
Executed(src, dest)
GenerateEvents(src, dest)
```
Example implementations of the CombatLogic would be
1. **HitChanceLogic**: This builds a snapshot of the evasion vs hit chance between source and destination.
2. **DamageLogic**: This builds a snapshot of what the damage would be if calculated.

### **[LogicBlob]**
A logic blob contains a Combination of one or many **ICombatLogic** instances. The goal here is to suggest that there is a requirement for a **ICombatLogic** to execute and it may rely on previous values executed from other **ICombatLogic** that are prepared in the **CombatOperation.Builder**

Lets pick apart this example from [CombatOperationFactory](../blob/develop/App/BattleSystem/Combat/Operation/CombatOperationFactory.cs)
```
CombatOperation.Builder builder = new CombatOperation.Builder();
builder.AddLogic(damageLogic)
    .Require(delegate (ICombatLogic[] conditions)
    {
        HitChanceLogic hitChance = (HitChanceLogic)conditions[0];
        return hitChance.Hits;
    }, hitChanceLogic);
```
The return type from `builder.AddLogic(damageLogic)` is the **LogicBlob**.

Here we are saying add logic for the `damageLogic`, but require this `delegate` method to execute to _true_ before attempting to calculate the `damageLogic`. We check the first **ICombatLogic** array position because it is the parameter we passed after the delegate in the `.Require(delegate, params ICombatLogic[])`. Thus because we passed HitChanceLogic as its parameter, it was pulled out and checked to be sure we could hit our target before processing the **DamageLogic**

### **[CombatOperation.Builder]**
This class ties together the series of LogicBlobs generated by adding CombatLogic, as well as signaling via the builder process that there should be a previous CombatLogic to be executed before we are allowed to execute the one we have added in the `LogicBlob.Require(delegate, conditions)` method.

Finally we complete the builder by passing the **EntityCombatResolver** instances that wrap both the source and destination battle entities.

Once the CombatOperation.Builder is complete by calling the `.Build(src, dest)`. This creates a fully prepared set of calculations that have been yet to be calculated and await merely the `CombatOperation.Execute()` method in which the src and dest will be passed to each logic blob to be calculated.

### **[EntityCombatResolver]**
This class mainly takes the **BattleEntity** and takes a snapshot of all stats, buff, equipment for making the calulations. These snapshots are done by wrapping all types of volatile properties like buffs or stats into a **CombatNode**.

Additionally when creating the src BattleEntity, we attempt to also pass in the skill information to be turned into a combat node for sake of allowing the skill to add its own properties to the captured node information.

### TLDR; KMS


[ICombatLogic]: ../blob/develop/App/BattleSystem/Combat/Operation/Result/ICombatLogic.cs
[LogicBlob]: ../blob/develop/App/BattleSystem/Combat/Operation/CombatOperation.cs#L176
[CombatOperation]: ../blob/develop/App/BattleSystem/Combat/Operation/CombatOperation.cs
[ICombatOperation]: ../blob/develop/App/BattleSystem/Combat/Operation/ICombatOperation.cs
[CombatNode]: ../blob/develop/App/BattleSystem/Combat/CombatNode/ICombatNode.cs
[EntityCombatResolver]: ../blob/develop/App/BattleSystem/Combat/CombatNode/EntityCombatResolver.cs
[BattleActionSkill]: ../blob/develop/App/BattleSystem/Actions/BattleActionSkill.cs
[CombatOperation.Builder]: ../blob/develop/App/BattleSystem/Combat/Operation/CombatOperation.cs#L41
[CombatOperationExecutor]: ../blob/develop/App/BattleSystem/Combat/Operation/CombatOperationExecutor.cs