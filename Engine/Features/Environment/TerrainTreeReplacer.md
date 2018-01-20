# Environment #

## Terrain tree replacer ##

### Description ###

This tool is intended to reduce processing of dense vegetation on terrains.
To achieve this goal, every tree on a given terrain is replaced by a given prefab and then is statically batched with other trees around.

### How to use ? ###

Simply attach the `Engine.TerrainTreeReplacer` script on a GameObject containing a `Terrain` component and fill the two input fields:

- **Replacers**: A list of prefabs that will replace the trees defined in the `Terrain` component, in the same order
- **Chunk Count**: The slicing of the terrain for static batching

### Notes ###

If *Replacers* length is not the same as the number of tree models defined for the terrain, the script is ignored and removed.

When statically batching trees together, the terrain can be sliced in sub-areas by setting the *Chunk Count* field. If both fields are non-zero positives, then terrain is divided in x * y chunks and each of those chunks are statically batching the trees it contains

![Chunk batching](https://github.com/Artemisia-Absinthium/GGJ18/wiki/Engine/Images/TerrainTreeReplacer0.png "On the left, no chunks, all trees are batched together. On the right, a 2x2 chunk slicing")

Another advantage of the terrain tree replacer is to allow reducing editor load by setting low representation of trees on the terrain and replacing them by high definition models at runtime.

<br/>

|[Home](https://github.com/Artemisia-Absinthium/GGJ18/wiki/)|[Next - Audio](https://github.com/Artemisia-Absinthium/GGJ18/wiki/Audio)|
|---|---|
