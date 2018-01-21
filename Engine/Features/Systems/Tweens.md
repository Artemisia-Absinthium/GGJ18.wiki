# Systems #

## Tweens ##

Tweens are the best way to improve the *wow effect* of a movement. Tweens are collections of simple functions that transform a value from a linear evolution to a more exotic evolution:

![Tween functions](https://github.com/Artemisia-Absinthium/GGJ18/wiki/Engine/Images/Tweens0.png "The different tweening functions with all ease variations")

### How does it work ? ###

The *TweenManager* allows getting new Tweens and hold a pool to optimize memory usage of tweens. *Tweens* are simple objects depending on time and retargeting the linear evolution of a value to a custom function. Every script can query a new Tween by defining the bounds of a value and the tweening function.

### How to use ? ###

To be able to use tweens, create an empty GameObject and attach the `Engine.TweenManager` script on it. Then in C# code, a tween can be queried using this function:

```c#
Engine.Tween myTween = Engine.TweenManager.Instance.CreateTween( 0.0f, 1.0f, 10.0f, Engine.TweenEase.OUT_BOUNCE, false );
```

The first two arguments defines the bounds of the input and the third is the time it takes for the input to go from one bound to the other. The fourth argument is the tweening function that is an enumeration value in the following format:

```c#
Engine.TweenEase.EASE_FUNC
```
Where `EASE` can be `IN`, `OUT` or `INOUT` and `FUNC` can be `LINEAR`, `QUAD`, `CUBIC`, `QUART`, `QUINT`, `SINE`, `EXPO`, `CIRC`, `ELASTIC`, `BACK` or `BOUNCE` ( see the image above to have a visual repreentation of each combination ).

The value of the tween can be gathered by calling `myTween.Value` and once completed, `myTween.Complete` returns `true`.

If the *Tween* is no more used, then it has to be collected by the *TweenManager* using the following code:

```c#
Engine.TweenManager.Instance.RemoveTween( myTween.ID );
```



<br/>

|[Previous - Triggers](https://github.com/Artemisia-Absinthium/GGJ18/wiki/Triggers)|[Home](https://github.com/Artemisia-Absinthium/GGJ18/wiki/)|[Next - User](https://github.com/Artemisia-Absinthium/GGJ18/wiki/User)|
|---|---|---|
