# Searcharr Bot
* `searcharr_password`
  * Used to authenticate as a regular user to add series/movies (`/start <password>`)
  * Type: string
  * Example: `searcharr_password = "this is my secret password"`
* `searcharr_admin_password`
  * Used to authenticate as admin to manage users (`/start <admin_password>`)
  * Type: string
  * Example: `searcharr_admin_password = "super secret admin password goes here"`

# Telegram
* `tgram_token`
  * This is your Telegram bot token
  * Type: string
  * Example: `tgram_token = "1000000000:ABCDEFGHIJKLMNOPQRSTUVWXYZ"`

# Sonarr
* `sonarr_enabled`
  * Enable Sonarr integration in Searcharr
  * Type: boolean
  * Options: `True` or `False`
  * Example: `sonarr_enabled = True`
* `sonarr_url`
  * The URL your Searcharr bot should use to connect to Sonarr
  * Type: string
  * Example: `sonarr_url = "http://192.168.0.100:8989"`
  * Example: `sonarr_url = "http://192.168.0.100/sonarr"`
* `sonarr_api_key`
  * API key Searcharr should use to interact with the Sonarr API
  * Type: string
  * Example: `sonarr_api_key = "9098576385d18446b7d2617b42e5cef1"`
* `sonarr_quality_profile_id`
  * Sonarr quality profile(s) to make available through Searcharr
  * Type: List (also allows a single string)
  * Example: `sonarr_quality_profile_id = ["HD - 720p/1080p", "Ultra-HD", "Any"]`
  * Note: You can use the exact profile name or profile id (or a mix)
  * Note: Include multiple profiles in the list to allow the user to choose
  * Note: Include only one profile in the list to prevent users from choosing
* `sonarr_add_monitored`
  * Add series to Sonarr as "monitored"
  * Type: boolean
  * Options: `True` or `False`
  * Example: `sonarr_add_monitored = True`
* `sonarr_search_on_add`
  * Tell Sonarr to start searching for each series when it's added
  * Type: boolean
  * Options: `True` or `False`
  * Example: `sonarr_search_on_add = True`
* `sonarr_tag_with_username`
  * Add a tag to each series added to Sonarr, indicating which Telegram user added the series
  * Type: boolean
  * Options: `True` or `False`
  * Example: `sonarr_tag_with_username = True`
  * Note: Tag format will be `searcharr-<username>` if the user has a Telegram username, otherwise `searcharr-<userid>` (the user's numeric Telegram user id)
* `sonarr_series_command_aliases`
  * Set the command(s) the bot should honor for adding series to Sonarr
  * Type: list
  * Example: `sonarr_series_command_aliases = ["series"]`
  * Example: `sonarr_series_command_aliases = ["series", "tv"]`
  * Example: `sonarr_series_command_aliases = ["tv", "anime"]`
  * Example: `sonarr_series_command_aliases = ["anime"]`
* `sonarr_series_paths`
  * Root folders users can pick from when adding a series to Sonarr
  * Type: list
  * Example: `sonarr_series_paths = ["/tv", "/anime"]`
  * Example: `sonarr_series_paths = ["/tv"]`
  * Note: You can use the root folder id or the full path, but the path must match exactly what's in Sonarr
  * Note: Leave the list empty to enable all root folders configured in Sonarr (e.g. `sonarr_series_paths = []`)

# Radarr
* `radarr_enabled`
  * Enable Radarr integration in Searcharr
  * Type: boolean
  * Options: `True` or `False`
  * Example: `radarr_enabled = True`
* `radarr_url`
  * The URL your Searcharr bot should use to connect to Radarr
  * Type: string
  * Example: `radarr_url = "http://192.168.0.100:7878"`
  * Example: `radarr_url = "http://192.168.0.100/radarr"`
* `radarr_api_key`
  * API key Searcharr should use to interact with the RadarrAPI
  * Type: string
  * Example: `radarr_api_key = "9098576385d18446b7d2617b42e5cef1"`
* `radarr_quality_profile_id`
  * Radarr quality profile(s) to make available through Searcharr
  * Type: List (also allows a single string)
  * Example: `radarr_quality_profile_id = ["HD - 720p/1080p", "Ultra-HD", "Any"]`
  * Note: You can use the exact profile name or profile id (or a mix)
  * Note: Include multiple profiles in the list to allow the user to choose
  * Note: Include only one profile in the list to prevent users from choosing
* `radarr_add_monitored`
  * Add series to Radarr as "monitored"
  * Type: boolean
  * Options: `True` or `False`
  * Example: `radarr_add_monitored = True`
* `radarr_search_on_add`
  * Tell Radarr to start searching for each movie when it's added
  * Type: boolean
  * Options: `True` or `False`
  * Example: `radarr_add_monitored = True`
* `radarr_tag_with_username`
  * Add a tag to each movie added to Radarr, indicating which Telegram user added the movie
  * Type: boolean
  * Options: `True` or `False`
  * Example: `radarr_tag_with_username = True`
  * Note: Tag format will be `searcharr-<username>` if the user has a Telegram username, otherwise `searcharr-<userid>` (the user's numeric Telegram user id)
* `radarr_min_availability`
  * Configure the "minimum availability" for movies added to Radarr
  * Type: string
  * Options: `"announced"`, `"inCinemas"`, `"released"`
  * Example: `radarr_min_availability = "released"`
* `radarr_movie_command_aliases`
  * Set the command(s) the bot should honor for adding movies to Radarr
  * Type: list
  * Example: `radarr_movie_command_aliases = ["movie"]`
  * Example: `radarr_movie_command_aliases = ["movie", "m"]`
  * Example: `radarr_movie_command_aliases = ["m"]`
* `radarr_movie_paths`
  * Root folders users can pick from when adding a movie to Radarr
  * Type: list
  * Example: `radarr_movie_paths = ["/movies", "/other-movies"]`
  * Example: `radarr_movie_paths = ["/movies"]`
  * Note: You can use the root folder id or the full path, but the path must match exactly what's in Radarr
  * Note: Leave the list empty to enable all root folders configured in Radarr (e.g. `radarr_movie_paths = []`)
