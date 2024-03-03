# SSHController
Inherits: **Node**  
## Description
## Properties
* **Variant** *client_config*  default: \<unknown\>
* **Array** *client_list*  default: \<unknown\>
* **Variant** *conf_dir*  default: \<unknown\>
* **Resource** *config_window*  default: \<unknown\>
* **Variant** *config_window_scene*  default: null
* **Resource** *execute_function_button*  default: \<unknown\>
* **Variant** *main_menu_button*  default: null
* **Node** *plugin_coordinator*  default: \<unknown\>
* **Array** *thread_pool*

## Methods
* **void** [add_client](#-void-add_client)(client_dict: Dictionary)
* **void** [add_new_client](#-void-add_new_client)(client_dict: Dictionary)
* **void** [edit_client_config](#-void-edit_client_config)(index: int, client_dict: Dictionary)
* **void** [exec_on_client](#-void-exec_on_client)(client_name: String, cmd: String)
* **void** [get_client](#-void-get_client)(client_name: String)
* **Array** [get_client_list](#-Array-get_client_list)()
* **void** [hide_config](#-void-hide_config)()
* **void** [load_client_config](#-void-load_client_config)()
* **void** [new_client](#-void-new_client)(client_name: String, ip: String, user: String, port: int, key_path: String)
* **void** [save_config](#-void-save_config)()
* **void** [show_config](#-void-show_config)()
## Enumerations

## Constants
• PLUGIN_NAME = "ssh"  
• EMPTY_CLIENT = {"ip": "", "key_path": "", "name": "", "port": 22, "user": ""}  

