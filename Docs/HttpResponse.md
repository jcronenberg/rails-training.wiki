# HttpResponse
Inherits: **RefCounted**  
## Description
## Properties
* **StreamPeer** *client*
* **Array** *cookies*  default: \<unknown\>
* **Dictionary** *headers*  default: \<unknown\>
* **String** *server_identifier*  default: "GodotTPD"

## Methods
* **void** [header_set](#-void-header_set)(field: StringName, value: Variant)
* **void** [json](#-void-json)(status_code: int, data: Variant)
* **void** [send](#-void-send)(status_code: int, data: String, content_type: Variant)
* **void** [send_raw](#-void-send_raw)(status_code: int, data: PackedByteArray, content_type: String)
* **void** [set_cookie](#-void-set_cookie)(name: String, value: String, options: Dictionary)
