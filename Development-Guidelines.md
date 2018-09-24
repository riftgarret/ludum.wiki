# Architecture Overview
## Organization
Our existing library of code has two focal points:
* Rift's [previous game project](https://github.com/riftgarret/alphac) has extensive implementation of battle flow/control. Now present in the game as the **App** Library.
* Rice's [Davfalcon library](https://github.com/RiceGnat/rpglibrary) handles data structures and number crunching.

The primary architecture for this game will be a offshoot the **MVP pattern**.  Scripts attached to `gameObjects` in the scene will represent the **View** layer. There will only be 1 **Presenter** class for each distinct user interface (ie: Combat screen, menu screen). There are classes that should represent dumb data models which should represent the **Model** portion. Then there should be classes that manage those models and report back to their caller as subsystems of the Presenter. 

### Presenter
Each scene or main interface will contain a single **Presenter** that should be responsible for running the scene. Additional scripts and game objects generated per scene should be picked up by the Presenter and handled accordingly. Due to the complexity that the presenter being the single focal point for each scene, we will try to extract out the logic that can be encapsulated into their own classes to simplify each component and work towards an **[SRP solution](https://www.oodesign.com/single-responsibility-principle.html)**. The logic for presenting and updating the model will be split out into sub components allowing data and views to flow through the presenter at a high level without getting lost into the details of low level logic. 

### View (Unity Monobehavior)
In most MVP patterns, the **Presenter** is a focal component managing the interaction between the data, services and the views. Due to the way Unity scenes are created, this is a bit of a challenge as most Unity tutorials often put several of those responsibilities into each script attached to each game object. Where in Unity promotes everyone has their own logic, and they all point to a single source, the MVP should reverse that so that each script will be considered as dumb as possible with almost no logic. References to that view from the presenter will allow the presenter to modify those view's properties. 

### Model
Models should also contain minimal logic. There can be error checking and how data is processed and updated but each raw model object should have a update-manager type component to wrap it. This will give us access to subscribe for changes, notify when certain conditions are met or update their state.

### Managers, Services, Subsystems
The hidden portion of this pattern is about what ties together the working mechanisms of the MVP pattern. These are Executors that may calculate a combat round, Managers that aggregate all of the status buffs for a character, or even a subsystem of the Presenter to track the time delta for a particular objective.

Additionl MVP resources:
* [MVP design pattern details](https://blog.rocketinsights.com/mvp-design-pattern/)
* [MVP to MVC: whats the difference (short)](https://stackoverflow.com/questions/2056/what-are-mvp-and-mvc-and-what-is-the-difference)
* [MVP to MVC: whats the difference (long)](https://www.infragistics.com/community/blogs/b/todd_snyder/posts/mvc-or-mvp-pattern-whats-the-difference)

## Building for Unity
Due to Unity's build process, ideally only the following should go into the Unity project itself:
* Code that is tightly coupled with the Unity engine itself, such as GameObject controllers and scene-specific scripting.
* Scripts that will benefit from iterative testing within the Unity editor.

The Davfalcon library is already designed as a **standalone .NET library**, with some Unity helper functions to facilitate working with the data structures inside the Unity engine. Currently, the target is for Rift to port as much of his existing game code to a standalone .NET library as well. Unity recompiles all the scripts in the project whenever the project is run in the editor, so by taking as much of the C# code out of the Unity project as possible we can **precompile DLLs** and **shorten build times**.

### TODO
The App library has been integrated and needs to be thoroughly vetted for where previous damage calculations were made. The App library previously has a few data structures to represent each type of combat and they are subject to be replaced by the Davfalcon library.

# Control flow
The **view** will basically be synonymous with the UI, and will obviously be responsible for displaying game state and relevant data to the player as well as accepting player commands. The **presenter** managing the scene should be responsible for hooking in delegates to the view so that the views stay independent to the presenters implementation. The presenter will react accordingly to each event by interacting with its subsystems and updating the model and directly setting view values as their require change.

## Model 
Models for the most part should be simple data structures for keeping track of state for their respective components. The model will provide classes for storing unit properties and tracking changes to unit stats, both persistent (equipment, level-ups) and volatile (combat buffs, damage).

The [Revelator](https://github.com/RiceGnat/rpglibrary/tree/master/Davfalcon.Revelator) library provides more specific classes that implement common RPG elements. It also has interfaces that exposes methods to perform various operations. Records of the operations performed will be returned to the calling layer.

A supplementary library will be used to provide game-specific implementations.

## Presenter (BattlePresenter)
The presenter should be responsible for kicking off and initializing all components involved with managing the scene. The initial phase, there should be a View interface layer that defines accessing all of the views exposed in the scene. New Views (GameObjects) created should be managed by its underlying implementation  expose methods corresponding to actions that units can perform and commands that the player can make. It should interact with the model through the given interfaces when it is required to resolve an action. It should also forward any results received from the model as part of its response to the view, transforming or wrapping as necessary.

## View (Unity)
Besides the UI, the view is also the layer that contains the actual entry point to the game, so it will be responsible for providing most of the game-specific implementations and calling the underlying layers with the appropriate configurations.

# Recommended Convention

## Presenter
There should only be one presenter per scene interface as stated before. The Presenter should be a separate class from the `MonoBehavior` script that its attached to. This is required for allowing the Presenter thats so core to be subject to simple unit tests. There should be an `Init(...)` method that the MonoBehavior class can call to kick off the initial behavior of the presenter.

Porting over all my Android sick skills and know-how.. A presenter should provide the following interface to be interacted with by its owner. 
```
- Initialize()
- SetView(ViewInterface)
- SaveState(TODO later for when a scene ends)
- LoadState(TODO later when a scene starts)
```

## Monobehavior scripts with Presenter:
The `MonoBehavior` script acts as a system delegate or owner for lack of a better term to provide and introduce Unity resources into the presenter. While this script is the starting point to the Presenter, it does not require this script to also be the **View** component of this pattern. However it should be responsible for setting the view. 

## Models
Models that need to be generated within the Unity editor require a bit of work and consistency for sake of understanding. While most Models are simple in definition, they are complex to setup and create and manage within the Unity framework. Lets take for example `Equipment` this is a simple class that contains attributes for equipment. How do we get this into the game? How can we test this? How can we modify each individual instance if their is some sort of equipment augmentation in the game? How can we do this and still have extensibility?

Im suggesting the approach in which we create 3 different classes that represent this state that should go through Unity:
* `ModelSO` This is the model's `ScriptedObject` which will exist in the editor. 
* `Model`. This is the model's non-scripted form that will be generated from the SO. 
* `ModelExt` This should be a property that encapsulates all properties that belong to the Model that are not handled by the scripted object. 

This allows us to recreate this complete model later if we save it by restoring the `Model` from the `ModelSO` then attaching the previously saved state. The ModelSO should have a method called `Model Extract()` allowing a recursive behavior of multiple scripted objects nested within each to be able to generate a normal version of its class through its process.
