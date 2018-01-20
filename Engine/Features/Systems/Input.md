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
- **XML Configuration**: If specified, the name of the XML file defining default actions and bindings

If the *XML Configuration* field is empty, the *InputManager* uses the default configuration defined in the inspector. Otherwise, it loads a XML file from any Resources folders that match the *XML Configuration* value.

**Warning**: The *XML Configuration* field value should ***not*** end with `.xml`.

Now you can access any action by using the following code:

```c#
// Get the Jump action
InputAction action = Engine.InputManager.Instance[ "Jump" ];
```

### Notes ###

#### InputAction caching ####

It is stringly recommended to cache *InputActions* whenever possible as the function to get an *InputAction* have a complexity in O(number of actions) where each iteration is a string comparison.

#### XML format ####

The format of the XML configuration is the following:

```xml
<inputs>
    <actions>
        <action id="Action1" keyboard-key="A" policy="KEYBOARD_AND_JOYSTICK">
            <joystick is-axis="false" button="JoystickButton1"/>
        </action>
        <action id="Action2" keyboard-key="B" policy="KEYBOARD_AND_JOYSTICK">
            <joystick is-axis="true">
                 <axis name="JoystickAxis1" positive="true" dead="0.2"/>
            </joystick>
        </action>
    </actions>
    <joysticks>
        <horizontal name="JoystickAxis2" dead ="0.2" is-inverted="false" />
        <vertical name="JoystickAxis3" dead="0.2" is-inverted="false" />
    </joysticks>
</inputs>
```

- Action1 uses a joystick button, so is-axis is set to false and button value is provided.
- Action2 uses a joystick axis, so is-axis is set to true and values of the axis are provided.
- the policy values are `ONLY_KEYBOARD`, `ONLY_JOYSTICK` or `KEYBOARD_AND_JOYSTICK`

| | | |
|---|---|---|
|[Previous - Audio](https://github.com/Artemisia-Absinthium/GGJ18/wiki/Audio)|[Home](https://github.com/Artemisia-Absinthium/GGJ18/wiki/)|[Next - Localization](https://github.com/Artemisia-Absinthium/GGJ18/wiki/Localization)|


|[Previous - Audio](https://github.com/Artemisia-Absinthium/GGJ18/wiki/Audio)|[Home](https://github.com/Artemisia-Absinthium/GGJ18/wiki/)|[Next - Localization](https://github.com/Artemisia-Absinthium/GGJ18/wiki/Localization)|
|---|---|---|
