# Game architecture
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