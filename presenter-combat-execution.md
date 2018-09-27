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

More details see: [Combat Execution Details](./combat-execution-details)

Additional example of stat breakdown from mouse hover:
![stat mouse hover](https://cdn.discordapp.com/attachments/491363743637307403/494937469880369152/Screen_Shot_2018-09-27_at_11.24.09_AM.png)

[ICombatLogic]: ../blob/develop/App/BattleSystem/Combat/Operation/Result/ICombatLogic.cs
[LogicBlob]: ../blob/develop/App/BattleSystem/Combat/Operation/CombatOperation.cs#L176
[CombatOperation]: ../blob/develop/App/BattleSystem/Combat/Operation/CombatOperation.cs
[ICombatOperation]: ../blob/develop/App/BattleSystem/Combat/Operation/ICombatOperation.cs
[CombatNode]: ../blob/develop/App/BattleSystem/Combat/CombatNode/ICombatNode.cs
[EntityCombatResolver]: ../blob/develop/App/BattleSystem/Combat/CombatNode/EntityCombatResolver.cs
[BattleActionSkill]: ../blob/develop/App/BattleSystem/Actions/BattleActionSkill.cs
[CombatOperation.Builder]: ../blob/develop/App/BattleSystem/Combat/Operation/CombatOperation.cs#L41
[CombatOperationExecutor]: ../blob/develop/App/BattleSystem/Combat/Operation/CombatOperationExecutor.cs