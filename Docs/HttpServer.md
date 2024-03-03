# HttpServer
Inherits: **Node**  
## Description
## Properties
* **Array** *_clients*
* **RegEx** *_header_regex*  default: \<unknown\>
* **RegEx** *_method_regex*  default: \<unknown\>
* **Array** *_routers*  default: \<unknown\>
* **TCPServer** *_server*
* **String** *bind_address*  default: "*"
* **int** *port*  default: 8080
* **String** *server_identifier*  default: "GodotTPD"

## Methods
* **void** [register_router](#-void-register_router)(path: String, router: Variant)
* **void** [start](#-void-start)()
* **void** [stop](#-void-stop)()
