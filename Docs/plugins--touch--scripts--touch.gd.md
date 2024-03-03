# "plugins/touch/scripts/touch.gd"
Inherits: **Control**  
## Description
## Properties
* **Vector2** _current_screen_size_
* **int** _device_max_abs_x_  default: 0
* **int** _device_max_abs_y_  default: 0
* **Variant** _device_options_  default: \<unknown\>
* **float** _divide_x_by_  default: 0.0
* **float** _divide_y_by_  default: 0.0
* **Variant** _event_lmb_  default: \<unknown\>
* **Variant** _grab_check_button_  default: \<unknown\>
* **Variant** _grab_touch_devices_script_
* **bool** _in_focus_  default: true
* **Node** _plugin_coordinator_  default: \<unknown\>
* **Variant** _reconnect_button_  default: \<unknown\>
* **Vector2** _window_area_max_  default: Vector2(0, 0)
* **Vector2** _window_area_min_  default: Vector2(0, 0)
* **bool** _x_changed_  default: false
* **bool** _y_changed_  default: false

## Methods
* **void** [calculate_divide_by](#-void-calculate_divide_by)()
* **void** [calculate_window_area](#-void-calculate_window_area)()
* **Variant** [get_devices](#-Variant-get_devices)()
* **void** [grab_device](#-void-grab_device)()
* **void** [handle_event](#-void-handle_event)()
* **void** [key_event](#-void-key_event)(state: Variant)
* **void** [load_config](#-void-load_config)()
* **void** [reconnect_device](#-void-reconnect_device)()
* **void** [set_device](#-void-set_device)(device_name: Variant)
* **void** [ungrab_device](#-void-ungrab_device)()
* **void** [x_coord_event](#-void-x_coord_event)(new_x: Variant)
* **void** [y_coord_event](#-void-y_coord_event)(new_y: Variant)
## Enumerations

## Constants
• PLUGIN_NAME = "touch"
• DEFAULT_CONFIG = {"Default Device": ""}

## Property Descriptions

