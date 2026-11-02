# Configuration

Searcharr supports Sonarr and Radarr. Readarr support was removed in v3.4.0.

For file-based configuration, copy [settings-sample.py](https://github.com/toddrob99/searcharr/blob/beta/settings-sample.py) to **data/settings.py** and edit its values. The data directory is mounted at /app/data in Docker.

Starting with **3.5.0-beta.1**, configuration can also come entirely or partly from environment variables. This is currently available on the beta branch and the toddrob/searcharr:beta image; the stable latest image will gain it in the next release. See [Environment variables](Environment-Variables) for naming, JSON list syntax, Compose examples, and migration instructions.

The priority is **environment variables > data/settings.py > built-in defaults**. A root settings.py is automatically copied into data/ only if the data copy does not exist. When both files exist, the data copy is used. Environment overrides do not modify either file.

## Required configuration

Set tgram_token, and the URL and API key for each enabled service. Both services default to enabled; disable the one you do not use. Choose user and administrator passwords according to the authentication behavior described below. Quality profiles and root folders can be selected by name/path or numeric ID.

All defaults below are built in for the new beta loader. Existing complete settings files continue to work. Values in Python files use Python syntax (True/False and lists); environment values use the formats in the environment-variable guide.

## Searcharr bot

| Setting | Default | Meaning |
|---|---|---|
| `searcharr_password` | `''` | Password for regular-user authentication with `/start`. An empty value allows passwordless user registration. |
| `searcharr_admin_password` | `''` | Password for administrator authentication with `/start`. Set this to enable new admin authentication; an empty value cannot authenticate an admin. |
| `searcharr_language` | `'en-us'` | Language filename without `.yml`, such as `en-us` or `pt-br`. See [Language Translations](Language-Translations). |
| `searcharr_start_command_aliases` | `['start']` | Authentication commands, without the leading slash. |
| `searcharr_help_command_aliases` | `['help']` | Help commands, without the leading slash. |
| `searcharr_users_command_aliases` | `['users']` | Administrator user-management commands, without the leading slash. |

## Telegram

| Setting | Default | Meaning |
|---|---|---|
| `tgram_token` | `''` | Telegram bot token from [BotFather](https://core.telegram.org/bots#how-do-i-create-a-bot). Required. |

## Sonarr

| Setting | Default | Meaning |
|---|---|---|
| `sonarr_enabled` | `True` | Enable Sonarr. Set to `False` if this installation only uses Radarr. |
| `sonarr_url` | `''` | Sonarr base URL, including `http://` or `https://` and any URL base, e.g. `http://nas:8989` or `https://host/sonarr`. Required when enabled. |
| `sonarr_api_key` | `''` | API key from Sonarr's Settings > General. Required when enabled. |
| `sonarr_quality_profile_id` | `['HD - 720p/1080p']` | Quality-profile names or numeric IDs. Multiple entries prompt the user to choose; `[]` enables all profiles. |
| `sonarr_add_monitored` | `True` | Mark added series as monitored. |
| `sonarr_search_on_add` | `True` | Ask Sonarr to search for episodes when a series is added. |
| `sonarr_tag_with_username` | `True` | Tag additions with `searcharr-<username>`, or `searcharr-<numeric Telegram user ID>` if no username is available. |
| `sonarr_forced_tags` | `[]` | Tag names applied to every added series. Missing tags are created. `[]` adds no forced tags. |
| `sonarr_allow_user_to_select_tags` | `True` | Allow the user to choose tags during the add flow. |
| `sonarr_user_selectable_tags` | `[]` | Selectable tag names; missing tags are created. `[]` offers existing tags except forced tags and `searcharr-*` tags. |
| `sonarr_series_command_aliases` | `['series']` | Series-search commands, without the leading slash; e.g. `["series", "tv"]`. |
| `sonarr_series_paths` | `[]` | Exact Sonarr root-folder paths or numeric IDs. `[]` enables all configured folders; multiple entries prompt the user. |
| `sonarr_season_monitor_prompt` | `False` | Prompt to monitor All, First, or Latest season(s). Otherwise all seasons are monitored when adding the series. |

## Radarr

| Setting | Default | Meaning |
|---|---|---|
| `radarr_enabled` | `True` | Enable Radarr. Set to `False` if this installation only uses Sonarr. |
| `radarr_url` | `''` | Radarr base URL, including `http://` or `https://` and any URL base, e.g. `http://nas:7878`. Required when enabled. |
| `radarr_api_key` | `''` | API key from Radarr's Settings > General. Required when enabled. |
| `radarr_quality_profile_id` | `['HD - 720p/1080p']` | Quality-profile names or numeric IDs. Multiple entries prompt the user to choose; `[]` enables all profiles. |
| `radarr_add_monitored` | `True` | Mark added movies as monitored. |
| `radarr_search_on_add` | `True` | Ask Radarr to search when a movie is added. |
| `radarr_tag_with_username` | `True` | Tag additions with `searcharr-<username>`, or `searcharr-<numeric Telegram user ID>` if no username is available. |
| `radarr_forced_tags` | `[]` | Tag names applied to every added movie. Missing tags are created. `[]` adds no forced tags. |
| `radarr_allow_user_to_select_tags` | `True` | Allow the user to choose tags during the add flow. |
| `radarr_user_selectable_tags` | `[]` | Selectable tag names; missing tags are created. `[]` offers existing tags except forced tags and `searcharr-*` tags. |
| `radarr_min_availability` | `'released'` | Minimum movie availability: `announced`, `inCinemas`, or `released`. |
| `radarr_movie_command_aliases` | `['movie']` | Movie-search commands, without the leading slash; e.g. `["movie", "m"]`. |
| `radarr_movie_paths` | `[]` | Exact Radarr root-folder paths or numeric IDs. `[]` enables all configured folders; multiple entries prompt the user. |

## Lists, authentication, and selection behavior

- Profile lists and root-folder lists accept exact names/paths or positive integer IDs, including a mix such as ["HD - 720p/1080p", 2]. A single string or integer in a Python settings file is also accepted. Environment values must always be JSON arrays.
- Empty profile or root-folder lists enable all entries configured in the corresponding service. If none of the supplied profiles/folders match, Searcharr logs a warning and uses all available entries. One available choice skips that prompt; several choices let the user select.
- Tag settings contain tag names. Forced tags and user-selectable tags that do not exist are created during service initialization. An empty user-selectable list offers existing tags except forced tags and searcharr-* tags.
- Command aliases omit the slash and must meet Telegram's command naming rules: lowercase letters, digits, and underscores, up to 32 characters. An empty alias list disables that command's registration.
- Authenticate with /start followed by the configured password. Use private chat for passwords, particularly administrator authentication. Existing authorized users are stored in the database; changing a password does not revoke their existing access.
- A blank regular-user password allows passwordless registration. A blank admin password cannot grant administrator access. Set a distinct nonempty admin password when administrators need to authenticate.
- A series' season-monitor choice is made when it is initially added; Searcharr does not currently add additional seasons to a series it considers already present.

For language setup, see [Language Translations](Language-Translations). For logging, see [Enable Debug Logging](Enable-Debug-Logging).
