



# Systems #

## Audio ##

The audio system allows creating simple sound world. This is more realistic than the default sound system that does not handle propagation.

The system is divided in 4 sub-classes and one manager:
- **AudioRoom**: A rectangular parallelepiped definiing a sound area
- **AudioGate**: Audio gates are connections between audio rooms
- **AudioEmitter**: An emitter of sound in 3D space
- **AudioReceiver**: The point in 3D that receive sounds, usually the camera or the character
- **AudioGraph**: A manager class that handle the graph of rooms and gates and manage audio propagation

### How does it work ? ###

The core of this system is a graph between the rooms that is computed at the start of the scene. Then, each update the paths between the *AudioReceiver* and the *AudioEmitters* are updated by running a Dijkstra algorithm through the graph. Finally, a virtual position is computed by projecting the audio source in the direction and the distance traveled by the sound.

This behaviour is described in the following diagram. The green boxes are *AudioRooms*, the blue ones are *AudioGates*, the ear is the *AudioReceiver* and the speaker in the first image is an *AudioEmitter*. The path between *AudioEmitter* and *AudioReceiver* is in red and the virtual position od the `AudioSource` is projected on the orange line and is at the black speaker position in the second image:

![Audio propagation principle](](https://github.com/Artemisia-Absinthium/GGJ18/wiki/Engine/Images/Audio0.png "First image is initial state, second image contains paths and virtual position of AudioSource")

The sound world should be static and may not move. This is for performance reasons because a complete recomputing of Dijkstra would cost too much at runtime. This can still be done by calling the `RegenerateGraph()` method of `AudioGraph`

### How to use ? ###

#### AudioRoom ####

To create *AudioRooms*, add the `Engine.AudioRoom` component to an empty GameObject and set the **Density** input field. It defines how much is the sound attenuated when passing through the room. The more the density, the more the cost of passing through this room. The size of the room can be adjusted using the scale value of the `Transform` component of the GameObject.

**Warning**: The *AudioRoom* and *AudioGate* is not affected by the rotation of the GameObject.

#### AudioGate ####

Once two *AudioRooms* have been created, an *AudioGate* can be created between them. To do so, create an empty GameObject and attach the `Engine.AudioGate` component on it. Place the audio gate between the two rooms ( the two *AudioRooms* must be in contact ) and drag the references of the two *AudioRooms* in the **Audio Room A** and **Audio Room B** fields of the *AudioGate*. The **Attenuation** value can be tweaked to modify the cost of the sound passing through this *AudioGate*. The size of the *AudioGate* is controlled by `Transform` size just like *AudioRooms*.

![Audio rooms and gate setup](](https://github.com/Artemisia-Absinthium/GGJ18/wiki/Engine/Images/Audio1.png "In the top, the script settings, in the bottom the result in editor")

#### AudioReceiver ####

The *AudioReceiver* is the object that will listen to the sound. It should already contains an `AudioListener` component. Add the `Engine.AudioReceiver` component to this GameObject to set it as the receiver.

#### AudioEmitter ####

Any GameObject containing an `AudioSource` component can be an *AudioEmitter*. Add the `Engine.AudioEmitter` script to the GameObject and fill the fields as follow:
- **Source**: The audio source handled by the emitter. This should reference an `AudioSource` component attached to the same GameObject
- **Mute**: Check to mute the sound of this *AudioEmitter*

**Warning**: If the `AudioSource` settings have to be changed, a `GetComponent<AudioSource>()` will not work as the *AudioEmitter* removes the original `AudioSource` component. To access the new `AudioSource`, use `GetComponent<Engine.AudioEmitter>().Source` instead.

#### AudioGraph ####

Now that all the components are set, create an empty game object and add the `Engine.AudioGraph` component. The current limitation is one *AudioGraph* per scene.
The fields to fill are the following:
- **Receiver**: A reference to the *AudioReceiver* that will receive audios
- **Preformances**: Defines the number of processed *AudioEmitters* per update
- **Emitter Lerp Factor**: How much are the virtual *AudioEmitter* positions lerped when moving

An additional **Debug Draw** boolean appears when `DEBUGGING` symbol is defined. It allows to draw connexions in the graph when running the game in the editor.

And... that's it! The audio system is ready to work.

| | | |
|---|---|---|
|[Previous - Terrain Tree Replacer](https://github.com/Artemisia-Absinthium/GGJ18/wiki/TerrainTreeReplacer.md)|[Home](https://github.com/Artemisia-Absinthium/GGJ18/wiki/)|[Next - Input](https://github.com/Artemisia-Absinthium/GGJ18/wiki/Input.md)|
