# CutScene #

*CutScene* is a scenaristic tool that allows creating complete cut-scenes in J-RPG dialog style.

![A J-RPG-style dialog](https://github.com/Artemisia-Absinthium/GGJ18/wiki/Game/Images/CutScene0.png)

![CutScene snapshot flow](https://github.com/Artemisia-Absinthium/GGJ18/wiki/Game/Images/CutScene4.png)

## Editor ##

The cutscene editor is split into two sub-editors:
- **Sprite editor**: Defines the sprites used in the cutscenes
- **Snapshot editor**: Allows editing the cutscene frame by frame

### Sprite editor ###

![The sprite editor window](https://github.com/Artemisia-Absinthium/GGJ18/wiki/Game/Images/CutScene3.png)

To be able to use images for characters when playing the cutscene, these images have to be registered in the sprite database.

The sprite editor is composed of the following items:
0. **Export button**: When cutscenes are all completed, this export all the cutscenes to the Resources folder.
1. **Save sprites button**: Save the sprite database. This saving is automatic when leaving the sprite editor.
2. **Sprite name**: Edits the name of a sprite. This is the name displayed in snapshot editor.
3. **Sprite reference**: Drag a sprite from hierarchy to this reference. Sprites ***HAVE TO BE*** in Resources folder.
4. **Delete button**: Delete the sprite. This shows a pop-up dialog to confirm deletion.
5. **Add button**: Press this button to add a new empty sprite.

#### Notes ####

There is a special sprite name, "none", that is used to define a no-sprite image.

Sprite names are identifiers: Starts with '_' or letter, then letters, numbers and '_', without whitspaces.

### Snapshot editor ###

![The snapshot editor window](https://github.com/Artemisia-Absinthium/GGJ18/wiki/Game/Images/CutScene2.png)

The *snapshot editor* allows creating frames of the cut-scene and transitions between frames.
For exemple, the flow described in the illustration 2 is composed of 4 snapshots and 6 transitions.

The snapshot 0 is always the entry point of the cutscene, but this can always be override by script ( like all transitions - see API for details ).

The *snapshot editor* window is composed of the following elements:
0. **Export button**: When cutscenes are all completed, this export all the cutscenes to the Resources folder.
1. **Load cutscene button**: Load a previously saved cutscene.
2. **Save cutscene button**: Save the current cutscene. If previously saved, no browsing dialog is shown and file is overwritten.
3. **Select snapshot**: Select the snapshot to edit.
4. **Add snapshot**: Add a new snapshot to the cutscene.
5. **Move snapshot**: Move the current snapshot to the left or to the right. This is useful to set the first snapshot of the cutscene.
6. **Delete snapshot**: Delete the current snapshot. A confirmation dialog shows up.
7. **Sprite name**: Set the name of the sprite to use in this position. The name is one taken from the sprite database.
8. **Remove sprite**: Remove the sprite at this position and set it to none.
9. **Text**: A localized string enum index to display in the bottom of the snapshot.
10. **Add choice button**: Add a choice to the choice table ( max. 4 choices ).
11. **Choice text**: Set the localized string enum index to display to the given choice.
12. **Choice target**: Defines in wich snapshot to go when the current choice is selected. Set it to **-1** to end cutscene.
13. **Remove choice**: Remove the current choice.
14. **Enable OK transition**: Enables transition when player press OK.
15. **OK transition target**: Defines in which snapshot to go when player press OK. Set it to **-1** to end cutscene.
16. **Enable delayed transition**: Enabled transition when there is no action from the player after a given time.
17. **Delayed transition target**: Defines in which snapshot to go when time is up. Set it to **-1** to end cutscene.
18. **Delayed transition time**: The delay between the beginning of the snapshot and the transition.

**INFO**: There is a missing number: under number 2, the name of the cutscene. All cutscenes must have a different name as it is used to identify cutscenes in a unique way when playing it.

## Scripting API ##

When a cutscene is designed and exported, it can be played using scripts.

First, create an empty GameObject and attach a `CutScenePlayer` component to it. This is going to be the manager that is used to play cutscenes. There is an `Adapter` field that needs to be filled in. The `Adapter` is a script that implement the `ICutSceneAdapterBase` interface and wich is designed to receive sprites and texts from the player and dispay it to the screne. There is a default `Adapter` called `CutSceneUIAdapter` that can be attached on any GameObject and then referenced to the `Adapter` field of the `CutScenePlayer`.

Now the only thing left to do is calling:

```c#
int instance = CutScenePlayer.Instance.Play( "My Scene Name" );
```

This will start the scene named "My Scene Name". *This is the name set in the `Cutscene Name` field of the *Snapshot editor* and not the name of the saved file!*

To finely control the cutscene flow, one can define a supervisor. A superisor is script implementing the `ICutSceneSupervisorBase` interface and that receive 3 callbacks:

```c#
// Called when the cutscene is about to transition from _previousSnapshot to _newSnapshot
// after the player has pressed OK.
bool OnCutSceneTransitionOk(
    string _cutSceneName, int _previousSnapshot,
    int _newSnapshot, ref int _nextScene );

// Called when the cutscene is about to transition from _previousSnapshot to _newSnapshot
// after the delay time is up.
bool OnCutSceneTransitionTime(
    string _cutSceneName, int _previousSnapshot,
    int _newSnapshot, ref int _nextScene );

// Called when the cutscene is about to transition from _previousSnapshot to _newSnapshot
// after the player has chosen the choice at index _choiceIndex.
bool OnCutSceneTransitionChoice(
    string _cutSceneName, int _previousSnapshot,
    int _newSnapshot, int _choiceIndex, ref int _nextScene );
```

All of the 3 methods returns a boolean that inform the `CutScenePlayer` if the transition should be overwritten. If true, then the `_nextScene` value has to be set to the index of an existing snapshot or -1 to end the cutscene.

To play a cutscene using a supervisor, use the following code:

```c#
int instance = CutScenePlayer.Instance.Play( "My Scene Name", mySupervisor );
```

It is always possible to retreive the state of a cutscene by calling one of the following functions:

```c#
// True if a cutscene is currently playing, false otherwise
bool isPlaying = CutScenePlayer.Instance.IsPlaying();

// True if the given instance is the currently played cutscene, false otherwise, even if another cutscene is playing
bool isPlaying = CutScenePlayer.Instance.IsPlaying( instance );

// True if the given instance is no more playing but terminated. False otherwise
bool isFinished = CutScenePlayer.Instance.HasFinished( instance );
```

Strings used in texts of the snapshots can contains arguments ( ex: "My name is {1}!" ). In this case, arguments can be provided to the `CutScenePlayer` using this code:

```c#
// instance is the instance returned by the Play function
// 1 is the index of the argument
// characterName is an arbitrary object on which ToString() is called when formatting
CutScenePlayer.Instance.SetArgument( instance, 1, characterName );
```

There is a maximum of 10 arguments, from index 1 to 11. The argument 0 is reserved for the new-line character (`\n`).

<br/>

|[Home](https://github.com/Artemisia-Absinthium/GGJ18/wiki/)|
|---|