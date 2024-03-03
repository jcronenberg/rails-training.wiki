# "plugins/touch/scripts/touch.gd"
Inherits: **Control**  
## Description
## Properties
* **Vector2** *current_screen_size*
* **int** *device_max_abs_x*  default: 0
* **int** *device_max_abs_y*  default: 0
* **Variant** *device_options*  default: \<unknown\>
* **float** *divide_x_by*  default: 0.0
* **float** *divide_y_by*  default: 0.0
* **Variant** *event_lmb*  default: \<unknown\>
* **Variant** *grab_check_button*  default: \<unknown\>
* **Variant** *grab_touch_devices_script*
* **bool** *in_focus*  default: true
* **Node** *plugin_coordinator*  default: \<unknown\>
* **Variant** *reconnect_button*  default: \<unknown\>
* **Vector2** *window_area_max*  default: Vector2(0, 0)
* **Vector2** *window_area_min*  default: Vector2(0, 0)
* **bool** *x_changed*  default: false
* **bool** *y_changed*  default: false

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

