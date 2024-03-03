# Macroboard
Inherits: **Control**  
## Description
A board that contains [ShellButton](ShellButton)s which can execute all kind of functions.
## Properties
* **Vector2** [button_min_size](#-Vector2-button_min_size)
* **String** [conf_dir](#-String-conf_dir)  default: \<unknown\>
* ["scripts/auto_load/global_signals.gd"] [global_signals](#-"scripts/auto_load/global_signals.gd"-global_signals)  default: \<unknown\>
* **bool** [keep_buttons_square](#-bool-keep_buttons_square)  default: true
* **Dictionary** [layout](#-Dictionary-layout)
* [Config](Config) [layout_config](#-Config-layout_config)  default: \<unknown\>
* **Array** [layout_instances](#-Array-layout_instances)  default: \<unknown\>
* **PackedScene** [macro_row](#-PackedScene-macro_row)  default: \<unknown\>
* **Vector2** [max_buttons](#-Vector2-max_buttons)
* **PackedScene** [no_button](#-PackedScene-no_button)  default: \<unknown\>
* ["scripts/auto_load/plugin_coordinator.gd"] [plugin_coordinator](#-"scripts/auto_load/plugin_coordinator.gd"-plugin_coordinator)  default: \<unknown\>
* **PackedScene** [shell_button](#-PackedScene-shell_button)  default: \<unknown\>
* **Variant** [tmp_button](#-Variant-tmp_button)
* **int** [tmp_button_position](#-int-tmp_button_position)  default: -1

## Methods
* **void** [add_or_edit_button](#-void-add_or_edit_button)(button: Variant, button_dict: Dictionary)
* **void** [delete_button](#-void-delete_button)(button: Variant)
* **void** [edit_button](#-void-edit_button)(button: Variant)
## Enumerations

## Constants
• PLUGIN_NAME = "macroboard"  
• BUTTON_GAP = 10  
• DEFAULT_CONFIG = {"Size": {"X": 8, "Y": 5}, "Square buttons": true}  

## Property Descriptions
### • **Vector2** button_min_size
Minimum size for all [ShellButton](ShellButton)s.
### • **String** conf_dir
default: \<unknown\>

Current config directory
### • ["scripts/auto_load/global_signals.gd"] global_signals
default: \<unknown\>

**b**Instance[/b] from where global signals originate.
### • **bool** keep_buttons_square
default: true

Flag if buttons are supposed to be maximum size or keep square (square can leave a gap at the bottom).
### • **Dictionary** layout
Array that contains the **b**information[/b] of all buttons. FIXME currently not an array, but a dict with an Array at "Page0"
### • [Config](Config) layout_config
default: \<unknown\>

[Config](Config) that handles layout saving and loading.
### • **Array** layout_instances
default: \<unknown\>

Array that contains the **b**instances[/b] of all buttons.
### • **PackedScene** macro_row
default: \<unknown\>

**b**Resource[/b] for creating rows.
### • **Vector2** max_buttons
The amount of rows and columns this [Macroboard](Macroboard) is supposed to have.
### • **PackedScene** no_button
default: \<unknown\>

**b**Resource[/b] for creating new [NoButton](NoButton)s.
### • ["scripts/auto_load/plugin_coordinator.gd"] plugin_coordinator
default: \<unknown\>

**b**Instance[/b] of plugin coordinator.
### • **PackedScene** shell_button
default: \<unknown\>

**b**Resource[/b] for creating new [ShellButton](ShellButton)s.
### • **Variant** tmp_button
Instance of temporary button that gets placed when a button is being dragged.
### • **int** tmp_button_position
default: -1

Current Position of the temporary button in [member layout_instances]. Is -1 when [member tmp_button] doesn't exist.

