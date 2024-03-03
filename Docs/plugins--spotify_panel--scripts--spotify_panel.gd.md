# "plugins/spotify_panel/scripts/spotify_panel.gd"
Inherits: **Control**  
## Description
## Properties
* **String** *access_token*
* **String** *album*
* **String** *art_url*
* **String** *artist*
* **String** *authorization_code*
* **String** *cache_dir_path*  default: \<unknown\>
* **String** *client_id*
* **String** *client_secret*
* **Variant** *conf_dir*  default: \<unknown\>
* **bool** *config_completed*  default: false
* **String** *config_stage1_text*  default: "No existing configuration for the Spotify Panel found\nYou need to create a developer application\nInstructions can be found [url=https://github.com/jcronenberg/DreamDeck#connect-to-spotifys-api]here[/url]\n\nEnter the Client ID"
* **String** *config_stage2_text*  default: "Enter the Client Secret"
* **Variant** *credentials*  default: \<unknown\>
* **Variant** *cur_data*
* **Variant** *cur_device_data*
* **Array** *device_list*  default: \<unknown\>
* **float** *devices_delta*  default: 4.0
* **float** *devices_refresh*  default: 5.2
* ["scripts/helper/downloader.gd"] *downloader*
* **String** *encoded_client*
* **Node** *http_get*  default: \<unknown\>
* **Node** *http_get_devices*  default: \<unknown\>
* **Node** *http_post*  default: \<unknown\>
* **Variant** *http_server*
* **Variant** *input_scene*
* **int** *input_stage*  default: 0
* **float** *metadata_delta*  default: 1.0
* **float** *metadata_refresh*  default: 1.0
* **bool** *play_state*  default: false
* **bool** *playback_active*  default: true
* **Node** *plugin_coordinator*  default: \<unknown\>
* **String** *refresh_token*
* **int** *repeat_state*  default: 0
* **Array** *repeat_textures*  default: \<unknown\>
* **bool** *shuffle_state*  default: false
* **String** *track_name*
* **float** *volume_state*  default: 0.0
* **bool** *wait_to_update*  default: false

## Methods
* **void** [change_cover](#-void-change_cover)(filename: Variant)
* **void** [clear_cache](#-void-clear_cache)()
* **String** [config_stage3_text](#-String-config_stage3_text)()
* **String** [create_auth_link](#-String-create_auth_link)()
* **void** [create_config](#-void-create_config)()
* **Variant** [create_texture_from_image](#-Variant-create_texture_from_image)(image_path: Variant)
* **void** [download_cover](#-void-download_cover)()
* **void** [generate_device_list](#-void-generate_device_list)(data: Variant)
* **void** [handle_get](#-void-handle_get)(request: Variant, response: Variant)
* **void** [load_credentials](#-void-load_credentials)()
* **void** [load_plugin_config](#-void-load_plugin_config)()
* **void** [request_authorization](#-void-request_authorization)()
* **void** [request_new_token](#-void-request_new_token)()
* **void** [request_state](#-void-request_state)()
* **void** [send_command](#-void-send_command)(endpoint: Variant, method: Variant, no_update: Variant, body: Variant)
* **void** [send_get_command](#-void-send_get_command)(url: Variant, headers: Variant, method: Variant, body: Variant)
* **void** [set_output_device](#-void-set_output_device)(device: Variant, play: Variant)
* **void** [set_song_state](#-void-set_song_state)(data: Variant)
* **void** [set_state](#-void-set_state)(data: Variant)
## Enumerations

## Constants
• PLUGIN_NAME = "spotify_panel"  
• conf_lib = \<Object\>  
• DOWNLOADER = \<Object\>  
• repeat_modes = ["off", "context", "track"]  
• redirect_uri = "http://localhost:8888/callback"  
• scope = "user-modify-playback-state user-read-playback-state user-read-currently-playing"  
• base_api_url = "https://api.spotify.com/v1"  
• DEFAULT_CONFIG = {"Refresh Interval": 5.0}  

