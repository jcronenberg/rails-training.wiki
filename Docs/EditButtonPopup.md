# EditButtonPopup
Inherits: **PopupPanel**  
## Description
Popup for creating or editing buttons in [Macroboard](Macroboard).
## Properties
* **Node** [button_to_edit](#-Node-button_to_edit)
* **Node** [plugin_coordinator](#-Node-plugin_coordinator)  default: \<unknown\>

## Methods
* **Dictionary** [create_button_dict](#-Dictionary-create_button_dict)()
* **void** [fill_from_button_dict](#-void-fill_from_button_dict)(button_dict: Dictionary)
* **void** [fill_ssh_client_list](#-void-fill_ssh_client_list)(client_list: Array)
* **String** [get_selected_ssh_client](#-String-get_selected_ssh_client)()
* **void** [reset_prompt](#-void-reset_prompt)()
* **void** [show_popup](#-void-show_popup)(button: Variant)
## Property Descriptions
### • **Node** button_to_edit
**b**Instance[/b] of the button that is supposed to be edited.
### • **Node** plugin_coordinator
default: \<unknown\>

**b**Instance[/b] of plugin coordinator.

