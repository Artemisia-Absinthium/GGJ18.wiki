# Systems #

## Input ##

The Unity built-in input system does not allow flexibility for inputs. This is the reason a new Input system as been designed. This new system allows defining actions and binding keyboard, mouse and joystick inputs on it.

### How does it work ? ###

The input system relies on 2 classes:
- **InputAction**: Defines an action that the player can perform and the keys and axis bound to it
- **InputManager**: Udpate the *InputActions* each frame and allows getting actions

Each *InputAction* is associated to a user-defined enum value and some inputs:
- A keyboard input
- A joystick input

The actions can be gathered with 3 different policy: only keyboard, only joystick or both keyboard and joystick.

The *InputManager* is responsible of loading the action default bindings and updating their state each frame. Default bindings can be defined in a list of actions or by providing XML code.

### How to use ? ###

To be able to access actions and load default bindings, create an empty GameObject and attach the `Engine.InputManager` script on it. Then you have access to several options:
- **Actions**: The list of the actions
- **Joystick Horizontal Name**: The name of a Unity axis used for horizontal mouse movement when using joystick
- **Joystick Horizontal Dead Zone**: The size of the dead zone of the horizontal axis
- **Joystick Horizontal Is Inverted**: Is the horizontal axis inverted?
- **Joystick Vertical Name**: The name of a Unity axis used for vertical mouse movement when using joystick
- **Joystick Vertical Dead Zone**: The size of the dead zone of the vertical axis
- **Joystick Vertical Is Inverted**: Is the vertical axis inverted?
- **XML Coniguration**: If specified, the name of the XML file defining default actions and bindings

### Notes ###

| | | |
|---|---|---|
|[Previous - Audio](https://github.com/Artemisia-Absinthium/GGJ18/wiki/Audio)|[Home](https://github.com/Artemisia-Absinthium/GGJ18/wiki/)|[Next - Localization](https://github.com/Artemisia-Absinthium/GGJ18/wiki/Localization)|
