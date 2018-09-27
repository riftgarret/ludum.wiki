![Combat execution workflow](https://cdn.discordapp.com/attachments/228996535881433089/494705472163545135/unknown.png)

## Overview
1. (up flow) DeltaTime is calculated from Unity's `Update()` script and passed up through to the **BattleEntity**
2. `IF ACTION.PHASE == EXECUTE` and we trigger a round of combat from the **BattleActionSkill** execution method it will generate a **ICombatOperation**. One challenge in this app is how we can define unique skills to create unique calculated methods and behavior. 
3. (down flow) Starting from the **IBattleAction** an **ICombatOperation** event will be passed through the chain down to the **BattlePresenter**.
4. (up flow) The **ICombatOperation** is then passed to the **CombatOperationExecutor** whose responsibility is to execute that operation, apply damages, buffs, any world effects. When the operation is executed, it will generate a list of events that should be captured by the executor and processed later.
5. (down flow) Emitting the processed events. This process may need some thought. The original goal was to be able to capture both each action that can be placed into a Text log like in Paradox games, as seen here: ![Pillars Combat Text Log](https://cdn.discordapp.com/attachments/228996535881433089/494708295236452363/unknown.png). 

## CombatOperation of the esteemed ICombatOperation
The CombatOperation has probably the most complex logic of this process. The goal of the CombatOperation was to create a set of **Nodes** that each represent portion of the _calculation_ that would be captured and stored as its own data structure for future use. One challenge of this was that we cannot point back to live references of the existing **BattleEntity** because those stats might chance after the fact that the combat has happened. So during the **CombatOperation** creation stage, we capture all stats that would be used for that moment in time.




