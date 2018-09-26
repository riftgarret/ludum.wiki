![Skill Workflow](https://cdn.discordapp.com/attachments/228996535881433089/494552310291234827/unknown.png)
## Overview
1. (up flow) As `Update()` loop is processed from the Unity script. The **BattlePresenter** will forward those delta updates to push up to the **BattleAction**. 
2. (down flow) In the scenario that the previous **IBattleAction** notifies that it needs an assigned action, the **BattleEntity** will notify down the chain that it requires a skill.
3. (down flow) when that chain of notification reaches the **BattlePresenter**, the **BattlePresenter** will then queue the **BattleEntity** into its **actionRequiredQueue**. This will not be processed on this delta update from the presenter and will be processed before the next run loop in the next `Monobehaviour.Update()` call.
4. (up flow) On the next `Monobehaviour.Update()`, for each **BattleEntity** that exists in that queue, attempt to process it by checking its type whether it is a **PC** or **Enemy**. 
5. (up flow - isPC: NO) If the case that it is an **Enemy**, we process it by sending its **EnemyBattleEntity** into the **AISkillResolver**. This resolves how enemy skills and targeting is assigned. Read more about it [here](./enemy-targeting-workflow).
6. (down flow - isPC: NO) Resolving the enemy skill is done in the same thread as the original call and returns the resolved skill immediately.
7. (up flow -isPC: YES) The case when its a PC Character that needs a decision made. This process is handled by the **PCDecisionManager** managing the skill selection outside of this `Unity.Update()` loop. Read more about it [here](./pc-targeting-workflow).
8. (down flow - isPC: YES) Upon the user finishing the decision workflow from the user interface, the **PCDecisionManager** will notify via delegate that its decision was selected and the **BattlePresenter** will pick that up.
9. (up flow) In both cases of **6** and **8**, once the **BattlePresenter** receives the updated **IBattleAction** it will be assigned to the **BattleEntity** by going upstream through the **BattleEntityManager**.
10. Finally, once the **IBattleAction** is assigned, its state will be initialized such that it can start taking the **OnDeltaUpdate(deltaTime)** to process the action.
