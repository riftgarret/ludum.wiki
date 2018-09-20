# Architecture overview
## Organization
Our existing library of code has two focal points:
* Rift's [previous game project](https://github.com/riftgarret/alphac) has extensive implementation of battle flow/control.
* Rice's [Davfalcon library](https://github.com/RiceGnat/rpglibrary) handles data structures and number crunching.

Based on this, the ideal strategy for utilizing both of these resources is to layer Rift's battle logic around the Davfalcon library, adapting it to use the library's data structures and combat resolution. This allows us to adopt something resembling an **[MVC](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller) pattern**, where the Davfalcon library serves as the **model**, the Unity UI as the **view**, and Rift's ported battle code as the **controller**.

This also allows independent work to be done on each of the three main sections, as long as we maintain a relatively consistent interface between the layers.

## Building for Unity
Due to Unity's build process, ideally only the following should go into the Unity project itself:
* Code that is tightly coupled with the Unity engine itself, such as GameObject controllers and scene-specific scripting.
* Scripts that will benefit from iterative testing within the Unity editor.

The Davfalcon library is already designed as a **standalone .NET library**, with some Unity helper functions to facilitate working with the data structures inside the Unity engine. Currently, the target is for Rift to port as much of his existing game code to a standalone .NET library as well. Unity recompiles all the scripts in the project whenever the project is run in the editor, so by taking as much of the C# code out of the Unity project as possible we can **precompile DLLs** and **shorten build times**.

# Control flow
The **view** will basically be synonymous with the UI, and will obviously be responsible for displaying game state and relevant data to the player as well as accepting player commands. The view will pass commands to the **controller**, which will be responsible for maintaining game state as well as handling AI behaviors. The controller will delegate the majority of calculations to the **model**.

## Model (Davfalcon library)
The model will provide classes for storing unit properties and tracking changes to unit stats, both persistent (equipment, level-ups) and volatile (combat buffs, damage).

The [Revelator](https://github.com/RiceGnat/rpglibrary/tree/master/Davfalcon.Revelator) library provides more specific classes that implement common RPG elements. It also has interfaces that exposes methods to perform various operations. Records of the operations performed will be returned to the calling layer.

A supplementary library will be used to provide game-specific implementations.

## Controller (Rift's battle controller)
The controller should expose methods corresponding to actions that units can perform and commands that the player can make. It should interact with the model through the given interfaces when it is required to resolve an action. It should also forward any results received from the model as part of its response to the view, transforming or wrapping as necessary.

A possible long term goal could be to remove direct dependency on the Davfalcon library, instead using adapters to link the two libraries.

## View (Unity)
Besides the UI, the view is also the layer that contains the actual entry point to the game, so it will be responsible for providing most of the game-specific implementations and calling the underlying layers with the appropriate configurations.

We will also take advantage of the Unity editor and the editor classes provided in the Unity portions of the Davfalcon library to define game entities such as units and equipment that will be stored in the model's data structures.