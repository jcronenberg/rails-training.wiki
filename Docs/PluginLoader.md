# PluginLoader
## Description
The default plugin loader.

It loads [member scene] asynchronously and adds it to the scene tree (FIXME currently hardcoded to [member parent]).  
Example usage: 
```
extends PluginLoader

func _init():
    plugin_name = "Touch"
    scene = "res://plugins/touch/scenes/touch.tscn"
    parent = "/root/Main/VSeparator/MarginContainer/ControlsSeparator"
    allow_os = ["Linux"]
```
 If you want to do additional custom things you can overwrite the functions: 
```
func plugin_load():
    custom_things()

    # optionally you can call the super() method
    # to still execute the default plugin_load code
    super()
```
