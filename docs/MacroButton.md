# MacroButton
## Description
Base button for [Macroboard].

Overwrite the [method save] method and define how your button behaves when the [signal Button.pressed] signal is executed.  
If you need [signal Button.button_up] or [signal Button.button_down] take care to not break the required functionality of [Macroboard].  
Ensure also everything saved can also be set by the same name. So if you return a dict like:
```
{"config1": true, "config2": 2}
```
Your button should have
```
var config1: bool
var config2: int
```
