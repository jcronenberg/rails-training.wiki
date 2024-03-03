# PluginLoader
Inherits: **Node**  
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

## Properties
* **Variant** [_instance](#-Variant-_instance)  default: null
* **bool** [_loaded](#-bool-_loaded)  default: false
* **Array** [allow_os](#-Array-allow_os)  default: \<unknown\>
* **String** [parent](#-String-parent)
* **String** [plugin_name](#-String-plugin_name)
* **String** [scene](#-String-scene)

## Methods
* **void** [add_scene](#-void-add_scene)(resource: Variant)
* **void** [plugin_load](#-void-plugin_load)()
* **void** [plugin_unload](#-void-plugin_unload)()
## Property Descriptions
### • **Variant** _instance
default: null

Instance of [member scene] when loaded.
### • **bool** _loaded
default: false

Stores if plugin is loaded.
### • **Array** allow_os
default: \<unknown\>

OSes that your plugin supports.  
See *OS.get_name()* for what the possible values to whitelist.  
Empty/default allows all OSes.
### • **String** parent
**b**FIXME[/b] temporary, will be removed in the future when this isn't "hardcoded" anymore.
### • **String** plugin_name
Your plugin's name.  
**b**FIXME[/b] currently not utilised.
### • **String** scene
The scene your plugin wants to have loaded.  
Example: **code**"res://plugins/your_plugin/scenes/default_scene.tscn"[/code]

