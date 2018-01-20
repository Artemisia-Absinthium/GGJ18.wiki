# Systems #

## Triggers ##

The trigger system is a simple but powerful way to link together triggers and behaviours. For example a lever opening a door, a PNJ starting a quest, entering a room to begin a cutscene... This can be used everywhere to quickly give life to a world.

### How does it work ? ###

A trigger is attached on any GameObject and can be triggered in different ways depending on the trigger type:
- **BasicTrigger**: This trigger can only be triggered by script, using the `OnTrigger()` method
- **CollisionTrigger**: When a collision occurs, this one is triggered and send collision informations to it's *Behaviour*
- **DelayedTrigger**: Acts like the *BasicTrigger* but trig the *Behaviour* after a given time
- **TimedTrigger**: Acts like the *DelayedTrigger* but timer is started in the `Start` function.
- **TriggerTrigger**: Just like the *CollisionTrigger*, this trigger is trigged when a `UnityEngine.Trigger` is trigged

The *CollisionTrigger* and the *TriggerTrigger* have an additional option to allow or not to be triggered from script and thereby without `Collision` or `Collider` informations.

Users can also inherit the `Engine.TriggerBase` class and override the `OnTrigger` method to create specific conditions of triggering.

A trigger alone is uneffective. It has to trigger a **Behaviour**:
- **DisableBehaviourBehaviour**: When triggered, this *Behaviour* disable the given Component that inherits from `UnityEngine.Behaviour`
- **DisableGameObjectBehaviour**: When triggered, this *Behaviour* disable the given GameObject
- **EnableBehaviourBehaviour**: When triggered, this *Behaviour* enable the given Component that inherits from `UnityEngine.Behaviour`
- **EnableGameObjectBehaviour**: When triggered, this *Behaviour* enable the given GameObject
- **InvokeBehaviour**: When triggered, this *Behaviour* invoke the given method on a given `UnityEngine.MonoBehaviour`
- **MultipleBehaviour**: Allows triggering of more than one *Behaviour*
- **TweenLauncherBehaviour**: When triggered, this *Behaviour* start a *TweenAction* script

Users can also inherit the `Engine.BehaviourBase` class and override the `Trigger` method to achieve specific behaviours.

### How to use ? ###

The use of this system is pretty straightforward: attach triggers and behaviours on some GameObjects and set the references to achieve a specific goal.

#### Example ####

In this example, let's imagine the implementation of auto-save points:

![The setup of the scene](https://github.com/Artemisia-Absinthium/GGJ18/wiki/Engine/Images/Triggers0.png "When the Player enters the CheckPoint trigger, an auto save is triggered and the CheckPoint is disabled")

We already have a saving class with the following method:

```c#
SaveManager.Save(); // saves the game current state
SaveManager.LoadLastSave(); // reloads the last saved state
```

Let's create our trigger system on the CheckPoint GameObject:

![The trigger system](https://github.com/Artemisia-Absinthium/GGJ18/wiki/Engine/Images/Triggers1.png "The trigger trig the MultipleBehaviour that trig the DisableGameObjectBehaviour then the InvokeBehaviour")

When the player will enter the CheckPoint's trigger, it will trig the *DisableGameObjectBehaviour* then the *InvokeBehaviour* because of the propagation of the *MultipleBehaviour*. The *DisableGameObjectBehaviour* will ensure that this CheckPoint will not be triggered more than one time, and the *InvokeBehaviour* will call the `Save` method from the `SaveManager` script that is given in reference.

We could have imagined the same principle with a trap that invoke the `LoadLastSave` method when the player falls on it.

<br/>

|[Previous - Localization](https://github.com/Artemisia-Absinthium/GGJ18/wiki/Localization)|[Home](https://github.com/Artemisia-Absinthium/GGJ18/wiki/)|[Next - Tweens](https://github.com/Artemisia-Absinthium/GGJ18/wiki/Tweens)|
|---|---|---|
