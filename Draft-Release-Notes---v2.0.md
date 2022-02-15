# Version: 2.0-b3
Availability: [beta branch](https://github.com/toddrob99/searcharr/tree/beta) and docker tag: [toddrob/searcharr:beta](https://hub.docker.com/r/toddrob/searcharr/tags)

## New Features
* Minimum availability can be configured for movies added to Radarr (new setting `radarr_min_availability` with possible values `announced`, `inCinemas`, and `released`)
* Custom aliases/replacements for the `/series` and `/movie` commands (`sonarr_series_command_aliases` and `radarr_movie_command_aliases` which accept a list of commands e.g. `["series", "tv"]` or simply `["tv"]` (#25)
* A new `Add Series as Anime Type!` button will be presented when a series has "Anime" in the list of genres. This button will add the series to Sonarr with `seriesType=anime` instead of `seriesType=standard`.
* Allow user to select from multiple pre-approved quality profiles (change `sonarr_quality_profile_id` and/or `radarr_quality_profile_id` settings to lists, e.g. `"HD - 720p/1080p"` -> `["HD - 720p/1080p", "Ultra-HD"]`; leave a single value to force a path). (#14)
* Allow configuration of root folders to present to the user, or to force a single root folder for each of Sonarr/Radarr (add `sonarr_series_paths` and `radarr_movie_paths`, e.g. `["/first/root/folder/path", "/second/path"]`). Use an empty list (`[]`) to enable all root folders from Sonarr/Radarr. (#26)
* Add option to prompt user to monitor first, latest, or all season(s) when adding a series to Sonarr (add `sonarr_season_monitor_prompt=True` to `settings.py`; default is False, same as prior functionality, monitor all seasons) *Note*: There will be no way to monitor additional seasons through Searcharr after the series is added. That will have to be done in Sonarr directly. (#23)

## Fixes
* Searcharr reports success even when Sonarr/Radarr responds with HTTP 303 status (#11)