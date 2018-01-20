# Unity Engine Overlay #

- [Introduction](#introduction)
- [Features](#features)
  - [Environment](#environment)
  - [Systems](#systems)
  - [Utilities](#utilities)
- [API](#api)

## Introduction ##

This is a quick introduction to the *Unity Engine Overlay* and it's basic features.

The *Engine* is a set of different systems, helpers, custom editors and tools.

The current directory structure is as follow:

```
|---Engine/                        # Root directory
    |---Editor/                    # Contains editor code
        |---CustomEditors/         # Custom editor windows
        |---PropertyDrawers/       # Custom property drawers
    |---Environment/               # Contains scripts that process environment-related ( trees... )
    |---Launcher/                  # A C++ project to start the main program with custom arguments
    |---Systems/                   # The different systems of the engine
        |---Audio/                 # A custom sound propagation model
        |---Input/                 # Customizable input system for in-game action remapping
        |---Localization/          # A set of tools to help localizing game
        |---TriggerSystem/         # Set of triggers and behaviours
        |---Tween/                 # A simple but complete tweening system
        |---User/                  # User management system
    |---Tests/                     # Some tests of utilities
    |---Utilities/                 # A collection of useful tools
        |---Attributes/            # Custom attributes
        |---ComponentSerializers/  # Serializers for the different built-in components
        |---Debugging/             # Debugging tools
        |---Enums/                 # Basic enums
        |---Extension/             # Some system and unity class extensions ( Vector3... )
        |---Helpers/               # Set common of functions and class
        |---Optimization/          # Some basic systems to reduce memory and realtime processing costs
        |---Security/              # Features to validate game, encrypt data and hide variables in memory
```

When using the Unity Engine Overlay, you can define the DEBUGGING symbol to see gizmos and other debugging options in scripts

## Features ##

* ### Environment ###
  * [Terrain tree replacer](https://github.com/Artemisia-Absinthium/GGJ18/wiki/TerrainTreeReplacer)
* ### Systems ###
  * [Audio](https://github.com/Artemisia-Absinthium/GGJ18/wiki/Audio)
  * [Input](https://github.com/Artemisia-Absinthium/GGJ18/wiki/Input)
  * [Localization](https://github.com/Artemisia-Absinthium/GGJ18/wiki/Localization)
  * [Triggers](https://github.com/Artemisia-Absinthium/GGJ18/wiki/Triggers)
  * [Tweens](https://github.com/Artemisia-Absinthium/GGJ18/wiki/Tweens)
  * [User](https://github.com/Artemisia-Absinthium/GGJ18/wiki/User)
* ### Utilities ###
  * Attributes
    * [Tag selector](https://github.com/Artemisia-Absinthium/GGJ18/wiki/TagSelector)
  * Component Serializers
    * [Serializer](https://github.com/Artemisia-Absinthium/GGJ18/wiki/Serializer)
  * Debugging
    * [Wireframe](https://github.com/Artemisia-Absinthium/GGJ18/wiki/Wireframe)
    * [Graphic value debugger](https://github.com/Artemisia-Absinthium/GGJ18/wiki/GraphicValueDebugger)
  * Extensions
    * [Vector3](https://github.com/Artemisia-Absinthium/GGJ18/wiki/Vector3)
  * Helpers
    * [Pairs](https://github.com/Artemisia-Absinthium/GGJ18/wiki/Pairs)
    * [Toolbox](https://github.com/Artemisia-Absinthium/GGJ18/wiki/Toolbox)
  * Optimization
    * [Cache](https://github.com/Artemisia-Absinthium/GGJ18/wiki/Cache)
    * [Chunk (in progress)](https://github.com/Artemisia-Absinthium/GGJ18/wiki/Chunk)
    * [Object pool](https://github.com/Artemisia-Absinthium/GGJ18/wiki/ObjectPool)
    * [Scheduling](https://github.com/Artemisia-Absinthium/GGJ18/wiki/Scheduling)
  * Security
    * [Anti-cheat](https://github.com/Artemisia-Absinthium/GGJ18/wiki/AntiCheat)
    * [Game validation](https://github.com/Artemisia-Absinthium/GGJ18/wiki/GameValidation)
    * [Encryption](https://github.com/Artemisia-Absinthium/GGJ18/wiki/Encryption)

<br/>

|[Home](https://github.com/Artemisia-Absinthium/GGJ18/wiki/)|
|---|
