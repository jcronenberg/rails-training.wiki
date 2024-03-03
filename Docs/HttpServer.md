# HttpServer
Inherits: **Node**  
## Description
## Properties
* **Array** __clients_
* **RegEx** __header_regex_  default: \<unknown\>
* **RegEx** __method_regex_  default: \<unknown\>
* **Array** __routers_  default: \<unknown\>
* **TCPServer** __server_
* **String** _bind_address_  default: "*"
* **int** _port_  default: 8080
* **String** _server_identifier_  default: "GodotTPD"

## Methods
* **void** [register_router](#-void-register_router)(path: String, router: Variant)
* **void** [start](#-void-start)()
* **void** [stop](#-void-stop)()
## Property Descriptions

