# MacroButton
Inherits: **Button**  
## Description
Base button for [Macroboard](Macroboard).

Overwrite the [save()](#save) method and define how your button behaves when the *Button.pressed* signal is executed.  
If you need *Button.button_up* or *Button.button_down* take care to not break the required functionality of [Macroboard](Macroboard).  
Ensure also everything saved can also be set by the same name. So if you return a dict like:
```
{"config1": true, "config2": 2}
```
Your button should have
```
var config1: bool
var config2: int
```

## Properties
* **Variant** __global_signals_  default: \<unknown\>
* **float** __lift_timer_  default: 0.0
* **Variant** __lifted_  default: false

## Methods
* **Dictionary** [save](#-Dictionary-save)()
## Enumerations

## Constants
• _lifted_cooldown = 0.4

## Property Descriptions

