# Systems #

## Localization ##

The localization system help localizing strings ( and sounds in the future ). It is a simple manager and an editor window. The manager is used to get strings at runtime and change between languages. The editor allow setting the different strings ( and sounds in the future ).

### How does it work ? ###

First, two new scripts must be created user-side:
- A manager, inheriting `Engine.LocalizedStringManager<T>` and taking an enum type as generic argument
- An editor window, inheriting `Engine.LocalizedStringBuilder<T>` and taking the same enum as generic argument

The Editor window allows definining string values associated to each enum values, and this for all supported languages. Once strings have been defined, they are exported to a binary file that will be loaded by the manager at runtime.

When running the game, the manager can reload languages on demand by reading the binary file and returning strings for each enum values.

### How to use ? ###

First step is to create the enumeration and inherit the two classes.

Create a new script with a basic enumeration:

```c#
// Strings.cs
public enum Strings
{
    MAIN_MENU,
    CREDITS,
    PLAY,
    SETTINGS,
    EXIT,
    GAME_TITLE,
    COUNT
}
```

**Warning**: This enumeration ***MUST*** end with the *COUNT* value as it is parsed by the manager. This value has to be the last value of the enumeration.

Then create two other scripts, one for the editor and an other for the manager:

```c#
// LocStrEditor.cs
public class LocStrEditor : Engine.LocalizeStringBuilder<Strings> {}
```

```c#
// LocStrManager.cs
public class LocStrManager : Engine.LocalizedStringManager<Strings> {}
```

Now a new Editor menu should appear in `Engine/Localized strings`. Open it and edit the different strings:

![Localization editor window](https://github.com/Artemisia-Absinthium/GGJ18/wiki/Engine/Images/Localization0.png "The localization editor")

Once the string fields are filled, press the **Save** button to save temporary files and **Export** to create the binary file that will be loaded by the manager.

To be able to use localized strings in the code, create a new GameObject and attach the manager inherited from `Engine.LocalizedStringManager<T>` ( `LocStrManager` in the example ).

Now you can access the different strings by using the following code:

```c#
string gameTitle = LocStrManager.Instance.Get( Strings.GAME_TITLE );
```

### Notes ###

#### Execution order ####

If localized strings are required in `Awake` functions, it is recommended to set the script execution order for the manager to run before the scripts that need it. The binary loading is effectively performed during the call to manager's `Awake`.

#### Supported languages ####

The supported languages are defined in the script `Engine.LocalizedString`. You cand add other languages but this should match the static array defined in `Engine.UserGeneralOptions.s_supportedLanguages`

#### Change language at runtime ####

The current language can be changed at any time using the `LoadLang` function of the manager. For example, to load the french strings, simply call the following code:

```c#
LocStrManager.Instance.LoadLang( Engine.LocalizedString.Lang.FRENCH );
```

<br/>

|[Previous - Input](https://github.com/Artemisia-Absinthium/GGJ18/wiki/Input)|[Home](https://github.com/Artemisia-Absinthium/GGJ18/wiki/)|[Next - Triggers](https://github.com/Artemisia-Absinthium/GGJ18/wiki/Triggers)|
|---|---|---|
