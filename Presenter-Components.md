![Top Level Components](https://cdn.discordapp.com/attachments/491363743637307403/494399727882731521/unknown.png)

## PCDecisionManager
The PC Decision Manager is responsible for handling the state machine thats tied in with the UI for when a user needs to input a decision for a character. There are currently 2 Phases for making a decision: **SKILL** selection and **TARGET** selection. Once a skill has been selected, it will report back to the **BattlePresenter** and will be forwarded down the **BattleEntityManager** to be assigned as that PC's **BattleEntity.Action**

## BattleEntityManager
The Battle Entity Manager is responsible for managing the organization and filtering of all entities on the battle field. Mostly provides a way to grab different target groups of enemies such as by row or all enemies or all pcs.

### BattleEntity -> (PCBattleEntity, EnemyBattleEntity)
These encapsulate the battle properties that are assigned to the characters in this battle such as Buffs, Actions, Hps. The action portion is its own component as a **IBattleAction** due to the complexity of managing its turn state as the game progresses.

### IBattleAction
The battle action is a controller that wraps around a model of either a **IBattleSkill** from a **BattleActionSkill** or of a custom class like **BattleActionInitiative** to provide managing the progression of that action to be executed. The `IBattleAction.ExecuteCombatOperationDelegate`is responsible for reporting back evaluated **ICombatOperations** to through the chain of assignment of **Action -> BattleEntity -> BattleEntityManager -> BattlePresenter**. This portion is still under development.

### Character -> (PCCharacter, EnemyCharacter)
Characters are the configured class that represents character stats. Such as HPs, Base stats, equipment and so forth. The **EnemyCharacter** will have a reference to its **AISkillSetSO** which holds its AI logic for determining which skill to use in combat when a decision should be made.

## AISkillResolver
This peers at the Enemy's Character through **EnemyBattleEntity -> EnemyCharacter -> AISkillSet** and executes a random skill selection determined by both weight value of rule set and if the targeting requirements are met. Once a skill has been selected, it will report back to the **BattlePresenter** and will be forwarded down the **BattleEntityManager** to be assigned as that NPC's `BattleEntity.Action`

## CombatOperationExecutor
**ICombatOperations** that are received by the **BattlePresenter** will be executed by this **CombatOperationExecutor** the goal is to put the logic and generate **ICombatEvents** from this executor to be resolved by the Presenter or any of its subcomponents as implementation grows out. This is where if there is anything happening to the state of characters, it should be executed within this class and not from anywhere else within the code. 