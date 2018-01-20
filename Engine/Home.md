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

* Environment
  * [Terrain tree replacer](./Features/Environment/TerrainTreeReplacer.md)
* Systems
  * [Audio](./Features/Systems/Audio.md)
  * [Input](./Features/Systems/Input.md)
  * [Localization](./Features/Systems/Localization.md)
  * [Triggers](./Features/Systems/Triggers.md)
  * [Tweens](./Features/Systems/Tweens.md)
  * [User](./Features/Systems/User.md)
* Utilities
  * Attributes
    * [Tag selector](./Features/Utilities/TagSelector.md)
  * Component Serializers
    * [Serializer](./Features/Utilities/Serializer.md)
  * Debugging
    * [Wireframe](./Features/Utilities/Wireframe.md)
    * [Graphic value debugger](./Features/Utilities/GraphicValueDebugger.md)
  * Extensions
    * [Vector3](./Features/Utilities/Vector3.md)
  * Helpers
    * [Pairs](./Features/Utilities/Pairs.md)
    * [Toolbox](./Features/Utilities/Toolbox.md)
  * Optimization
    * [Cache](./Features/Utilities/Cache.md)
    * [Chunk (in progress)](Chunk.md)
    * [Object pool](./Features/Utilities/ObjectPool.md)
    * [Scheduling](./Features/Utilities/Scheduling.md)
  * Security
    * [Anti-cheat](./Features/Utilities/AntiCheat.md)
    * [Game validation](./Features/Utilities/GameValidation.md)
    * [Encryption](./Features/Utilities/Encryption.md)

[Home](../Home.md)
