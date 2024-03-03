# "plugins/spotify_panel/scripts/spotify_panel.gd"
Inherits: **Control**  
## Description
## Properties
* **String** _access_token_
* **String** _album_
* **String** _art_url_
* **String** _artist_
* **String** _authorization_code_
* **String** _cache_dir_path_  default: \<unknown\>
* **String** _client_id_
* **String** _client_secret_
* **Variant** _conf_dir_  default: \<unknown\>
* **bool** _config_completed_  default: false
* **String** _config_stage1_text_  default: "No existing configuration for the Spotify Panel found\nYou need to create a developer application\nInstructions can be found [url=https://github.com/jcronenberg/DreamDeck#connect-to-spotifys-api]here[/url]\n\nEnter the Client ID"
* **String** _config_stage2_text_  default: "Enter the Client Secret"
* **Variant** _credentials_  default: \<unknown\>
* **Variant** _cur_data_
* **Variant** _cur_device_data_
* **Array** _device_list_  default: \<unknown\>
* **float** _devices_delta_  default: 4.0
* **float** _devices_refresh_  default: 5.2
* ["scripts/helper/downloader.gd"] _downloader_
* **String** _encoded_client_
* **Node** _http_get_  default: \<unknown\>
* **Node** _http_get_devices_  default: \<unknown\>
* **Node** _http_post_  default: \<unknown\>
* **Variant** _http_server_
* **Variant** _input_scene_
* **int** _input_stage_  default: 0
* **float** _metadata_delta_  default: 1.0
* **float** _metadata_refresh_  default: 1.0
* **bool** _play_state_  default: false
* **bool** _playback_active_  default: true
* **Node** _plugin_coordinator_  default: \<unknown\>
* **String** _refresh_token_
* **int** _repeat_state_  default: 0
* **Array** _repeat_textures_  default: \<unknown\>
* **bool** _shuffle_state_  default: false
* **String** _track_name_
* **float** _volume_state_  default: 0.0
* **bool** _wait_to_update_  default: false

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

## Property Descriptions

