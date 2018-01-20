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
  * [[Terrain tree replacer|TerrainTreeReplacer]]
* ### Systems ###
  * [[Audio|Audio]]
  * [[Input|Input]]
  * [[Localization|Localization]]
  * [[Triggers|Triggers]]
  * [[Tweens|Tweens]]
  * [[User|User]]
* ### Utilities ###
  * Attributes
    * [[Tag selector|TagSelector]]
  * Component Serializers
    * [[Serializer|Serializer]]
  * Debugging
    * [[Wireframe|Wireframe]]
    * [[Graphic value debugger|GraphicValueDebugger]]
  * Extensions
    * [[Vector3|Vector3]]
  * Helpers
    * [[Pairs|Pairs]]
    * [[Toolbox|Toolbox]]
  * Optimization
    * [[Cache|Cache]]
    * [[Chunk (in progress)|Chunk]]
    * [[Object pool|ObjectPool]]
    * [[Scheduling|Scheduling]]
  * Security
    * [[Anti-cheat|AntiCheat]]
    * [[Game validation|GameValidation]]
    * [[Encryption|Encryption]]

[[Home|Home]]
