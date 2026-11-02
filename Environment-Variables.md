# Environment variables

Environment-variable configuration is available starting with **3.5.0-beta.1**, currently on the `beta` branch and the `toddrob/searcharr:beta` image. The stable `latest` image will gain this support in the next release. Existing file-based installations do not need to change.

All 33 supported settings can be supplied through environment variables. A `settings.py` file is optional.

## Priority and names

Highest priority first:

1. A defined `SEARCHARR_*` environment variable.
2. The setting in `data/settings.py`, if that file exists.
3. The built-in default.

Root `settings.py` is automatically copied to `data/settings.py` only when the data copy does not exist. When both exist, the data copy wins. Environment overrides are applied in memory and are never written back to either file.

Every environment name starts with `SEARCHARR_`. Existing `searcharr_*` settings do not get a second prefix: `searcharr_password` becomes `SEARCHARR_PASSWORD`, while `sonarr_url` becomes `SEARCHARR_SONARR_URL`. Unprefixed names such as `SONARR_URL` and `TGRAM_TOKEN` are not supported.

An unset variable falls back to the file or default. A defined empty string is an explicit override: it can clear a password, but it fails validation for a required token, enabled-service URL, or API key. Empty boolean values are invalid. Use `[]` for an empty list.

## Value formats

- **Strings:** supplied as text. Searcharr preserves whitespace and dollar signs.
- **Booleans:** `true/false`, `1/0`, `yes/no`, or `on/off`, case-insensitive.
- **Lists:** JSON arrays, such as `["series","tv"]`, `["HD - 720p/1080p",2]`, or `[]`. Comma-separated text and Python list syntax with single-quoted elements are not supported.
- **IDs:** profile and root-folder lists accept positive integer IDs as well as names/paths. Command aliases and tag lists contain nonempty strings.

Invalid values stop startup with the setting and environment-variable name in the error. Configuration errors do not print the supplied value. Missing optional settings use the defaults documented in the [configuration reference](Configuration-::-settings.py).

## New Docker Compose setup

Until the next stable release, use the beta image:

```yaml
services:
  searcharr:
    image: toddrob/searcharr:beta
    container_name: searcharr
    restart: unless-stopped
    volumes:
      - ./data:/app/data
      - ./logs:/app/logs
    env_file:
      - ./searcharr.env
    environment:
      TZ: America/New_York
```

Create `searcharr.env` beside the Compose file:

```dotenv
SEARCHARR_TGRAM_TOKEN=replace-with-your-telegram-bot-token
SEARCHARR_PASSWORD=choose-a-user-password
SEARCHARR_ADMIN_PASSWORD=choose-a-different-admin-password

SEARCHARR_SONARR_ENABLED=true
SEARCHARR_SONARR_URL=http://your-nas:8989
SEARCHARR_SONARR_API_KEY=replace-with-sonarr-api-key
SEARCHARR_SONARR_QUALITY_PROFILE_ID=["HD - 720p/1080p"]
SEARCHARR_SONARR_SERIES_COMMAND_ALIASES=["series","tv"]

SEARCHARR_RADARR_ENABLED=true
SEARCHARR_RADARR_URL=http://your-nas:7878
SEARCHARR_RADARR_API_KEY=replace-with-radarr-api-key
SEARCHARR_RADARR_QUALITY_PROFILE_ID=["HD - 720p/1080p"]
```

Use addresses reachable **from the container**. To use only one service, set the other service's `*_ENABLED=false`; its URL and API key are then optional. Both services default to enabled. Passwords are optional, but an empty user password permits passwordless registration, and a blank admin password cannot authenticate an administrator.

Start with `docker compose up -d`. Keep the data volume: it stores Searcharr's user and conversation database even without a settings file.

The repository's `docker-compose.yml` keeps its existing active configuration. Its new environment-variable examples are comments that can be enabled selectively. It still selects `latest` by default; change the image tag to `beta` when testing this feature before release.

### Quoting and environment files

Searcharr reads the process environment; it does not load `.env` files itself. Docker `--env-file` or Compose `env_file` passes a file into the container. Compose's automatic `.env` file is used for interpolation and does not automatically pass every entry to the container.

In a Compose `environment:` mapping, quote booleans and JSON arrays:

```yaml
environment:
  SEARCHARR_SONARR_ENABLED: "true"
  SEARCHARR_SONARR_SERIES_COMMAND_ALIASES: '["series","tv"]'
  SEARCHARR_SONARR_SERIES_PATHS: '["/tv",2]'
  SEARCHARR_SONARR_FORCED_TAGS: '[]'
```

Compose interprets dollar signs before Searcharr sees the value. Use single-quoted literal values in a Compose environment file when needed, or `$$` for a literal dollar sign in inline Compose YAML. Keep credentials out of version control.

## Migrate an existing installation

You may keep `data/settings.py` and override only selected values through environment variables. No file removal is needed for that mixed configuration.

For an environment-only installation:

1. Back up the current configuration and database.
2. Add all required credentials and any non-default settings to the container environment. Profiles, folders, aliases, and tags must use JSON arrays.
3. Rename **both** root `settings.py` and `data/settings.py` as backups, and remove any old individual settings-file bind mount. Leaving the root file can cause it to be copied back into `data/`.
4. Keep the data and logs volumes. Use the beta image until the next stable release.
5. Recreate the container with `docker compose up -d --force-recreate`. A plain container restart does not apply changes to its configured environment.
6. Check startup logs and test authentication, a movie search, and a series search. Startup reports configuration sources and the names of environment overrides.

To return to file-based configuration, restore `data/settings.py`, remove the environment overrides, and recreate the container. Restoring the file alone does not override variables that remain configured.

The [debug logging guide](Enable-Debug-Logging) explains how to collect more detail. API request debug logs can contain API keys, so redact credentials before sharing them.

## Complete environment-variable reference

See the [configuration reference](Configuration-::-settings.py) for defaults and descriptions.

| Setting | Environment variable | Type |
|---|---|---|
| `searcharr_password` | `SEARCHARR_PASSWORD` | string |
| `searcharr_admin_password` | `SEARCHARR_ADMIN_PASSWORD` | string |
| `searcharr_language` | `SEARCHARR_LANGUAGE` | string |
| `searcharr_start_command_aliases` | `SEARCHARR_START_COMMAND_ALIASES` | JSON array |
| `searcharr_help_command_aliases` | `SEARCHARR_HELP_COMMAND_ALIASES` | JSON array |
| `searcharr_users_command_aliases` | `SEARCHARR_USERS_COMMAND_ALIASES` | JSON array |
| `tgram_token` | `SEARCHARR_TGRAM_TOKEN` | string |
| `sonarr_enabled` | `SEARCHARR_SONARR_ENABLED` | boolean |
| `sonarr_url` | `SEARCHARR_SONARR_URL` | string |
| `sonarr_api_key` | `SEARCHARR_SONARR_API_KEY` | string |
| `sonarr_quality_profile_id` | `SEARCHARR_SONARR_QUALITY_PROFILE_ID` | JSON array |
| `sonarr_add_monitored` | `SEARCHARR_SONARR_ADD_MONITORED` | boolean |
| `sonarr_search_on_add` | `SEARCHARR_SONARR_SEARCH_ON_ADD` | boolean |
| `sonarr_tag_with_username` | `SEARCHARR_SONARR_TAG_WITH_USERNAME` | boolean |
| `sonarr_forced_tags` | `SEARCHARR_SONARR_FORCED_TAGS` | JSON array |
| `sonarr_allow_user_to_select_tags` | `SEARCHARR_SONARR_ALLOW_USER_TO_SELECT_TAGS` | boolean |
| `sonarr_user_selectable_tags` | `SEARCHARR_SONARR_USER_SELECTABLE_TAGS` | JSON array |
| `sonarr_series_command_aliases` | `SEARCHARR_SONARR_SERIES_COMMAND_ALIASES` | JSON array |
| `sonarr_series_paths` | `SEARCHARR_SONARR_SERIES_PATHS` | JSON array |
| `sonarr_season_monitor_prompt` | `SEARCHARR_SONARR_SEASON_MONITOR_PROMPT` | boolean |
| `radarr_enabled` | `SEARCHARR_RADARR_ENABLED` | boolean |
| `radarr_url` | `SEARCHARR_RADARR_URL` | string |
| `radarr_api_key` | `SEARCHARR_RADARR_API_KEY` | string |
| `radarr_quality_profile_id` | `SEARCHARR_RADARR_QUALITY_PROFILE_ID` | JSON array |
| `radarr_add_monitored` | `SEARCHARR_RADARR_ADD_MONITORED` | boolean |
| `radarr_search_on_add` | `SEARCHARR_RADARR_SEARCH_ON_ADD` | boolean |
| `radarr_tag_with_username` | `SEARCHARR_RADARR_TAG_WITH_USERNAME` | boolean |
| `radarr_forced_tags` | `SEARCHARR_RADARR_FORCED_TAGS` | JSON array |
| `radarr_allow_user_to_select_tags` | `SEARCHARR_RADARR_ALLOW_USER_TO_SELECT_TAGS` | boolean |
| `radarr_user_selectable_tags` | `SEARCHARR_RADARR_USER_SELECTABLE_TAGS` | JSON array |
| `radarr_min_availability` | `SEARCHARR_RADARR_MIN_AVAILABILITY` | string |
| `radarr_movie_command_aliases` | `SEARCHARR_RADARR_MOVIE_COMMAND_ALIASES` | JSON array |
| `radarr_movie_paths` | `SEARCHARR_RADARR_MOVIE_PATHS` | JSON array |


## Dependency updates

The beta build uses tested, pinned dependencies and runs automated configuration, API-routing, topic-routing, and dependency-audit checks before publishing. The Dependabot configuration schedules weekly Python, Docker base image, and GitHub Actions update PRs against `beta`, with no automatic merging. GitHub activates this configuration when it is present on the default branch (`main`).
