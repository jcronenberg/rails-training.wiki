# "scripts/auto_load/plugin_coordinator.gd"
Inherits: **Node**  
## Description
## Properties
* **Variant** _activated_plugins_
* **String** _conf_dir_  default: \<unknown\>
* **Dictionary** _plugin_configs_
* **Dictionary** _plugin_loaders_

## Methods
* **void** [change_activated_plugins](#-void-change_activated_plugins)(new_data: Variant)
* **void** [change_all_plugin_configs](#-void-change_all_plugin_configs)(new_data: Dictionary)
* **void** [discover_plugins](#-void-discover_plugins)()
* **Dictionary** [get_activated_plugins](#-Dictionary-get_activated_plugins)()
* **Dictionary** [get_all_plugin_configs](#-Dictionary-get_all_plugin_configs)()
* **Variant** [get_cache_dir](#-Variant-get_cache_dir)(plugin_name: String)
* **String** [get_conf_dir](#-String-get_conf_dir)(plugin_name: String)
* **Variant** [get_plugin_config](#-Variant-get_plugin_config)(plugin_name: String, plugin_default_config: Variant)
* **Variant** [get_plugin_loader](#-Variant-get_plugin_loader)(plugin_name: String)
* **void** [handle_activated_plugins](#-void-handle_activated_plugins)()
* **Array** [list_plugins](#-Array-list_plugins)()
* **String** [plugin_path](#-String-plugin_path)(plugin_name: Variant)
* **bool** [save_plugin_config](#-bool-save_plugin_config)(plugin_name: String, new_data: Variant)
## Enumerations

## Constants
• FILENAME = "plugins.json"
• DEFAULT_ACTIVATED_PLUGINS = {"macroboard": true, "spotify_panel": false}
• conf_lib = \<Object\>

## Property Descriptions

