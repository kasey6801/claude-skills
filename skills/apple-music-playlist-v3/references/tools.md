# Apple Music connector tools: quick reference

This summarises the applemusic-mcp tools as they appear at `--level api`, the level the skill is written for. Every tool takes an `action` plus the parameters listed for it. List-style actions also accept:

- `format`: `text`, `json`, `csv` or `none`
- `full=True`: every metadata field
- `export`: write the result to a file, readable through the `exports://` resource

## Contents
- [playlist](#playlist)
- [library](#library)
- [catalog](#catalog)
- [discover](#discover)
- [playback](#playback)
- [config](#config)
- [Passing tracks](#passing-tracks)
- [Not available at --level api](#not-available-at---level-api)

## playlist

| Action | Key parameters | Writes? |
|---|---|---|
| `list` | `filter` (loose name match) | no |
| `folders` | (none) | no (Mac only) |
| `tracks` | `playlist`, `limit` (default 500, 0 = all), `offset`, `filter`, `sort_by` | no |
| `search` | `playlist`, `query` (searches the tracks *inside* one playlist) | no |
| `create` | `name`, `description`, `folder` | yes |
| `add` | `playlist`, `track` and/or `album`, `artist`, `auto_add`, `dry_run`, `replace`, `allow_duplicates`, `verify` | yes |
| `copy` | `source`, `new_name` | yes |
| `sort` | `playlist`, `sort_by` (`artist`, `album`, `title`, `year`), `in_place`, `dry_run`, `new_name` | yes |
| `move` | `playlist`, `folder` (`A/B/C` path) | yes |
| `path` | `playlist` (shows its folder path) | no (Mac only) |
| `rename` | `playlist`, `new_name` | yes |
| `remove` | `playlist`, `track`, `artist` (removing one copy keeps the other copies) | yes |
| `delete` | `playlist` (prefer the 16-hex ID from `list`) | yes |

**Notes:**
- On a Mac, any `playlist` parameter also accepts the playlist's 16-character hex ID from `list`. That is the only safe way to pick between playlists with the same name.
- `add` skips duplicates unless `allow_duplicates=True`. It needs `auto_add=True` to reach songs the user doesn't own yet.
- `dry_run=True` on `add` previews the matches and the diff against what's already in the playlist.
- A playlist made in Music.app takes catalog songs in two steps: the song is added to the library over the API, then attached once iCloud syncs (usually seconds). If the reply says "re-run to attach", re-run the same add.
- Brand-new playlists can take a moment before the API accepts adds.

## library

| Action | Key parameters | Writes? |
|---|---|---|
| `search` | `query`, `types` (`songs`, `artists`, `albums`, `all`, `genre`), `limit` (default 25), `offset` | no |
| `browse` | `item_type` (`songs`, `albums`, `artists`, `videos`), `limit`, `offset` | no |
| `recently_added` | `limit` | no |
| `recently_played` | `limit` | no |
| `favorites` | (none) | no (Mac only) |
| `replay` | `year` (`""` = latest, `"2018"`, `"all-time"`, `"list"`), `types` (`songs`, `albums`, `artists`, `all`), `limit`, `offset` | no |
| `replay` with `replay_action="add"` | `year` | yes (adds Replay playlists to the library) |
| `add` | `track` / `album`, `artist` (catalog songs into the library) | yes |
| `rate` | `rate_action` (`love`, `dislike`, `get`, `set`), `track`, `artist`, `stars` | yes |
| `remove` | `track`, `artist` (removes from the whole library) | yes, destructive |
| `snapshot` | (none; saves a library snapshot for later comparison) | writes a local file only |

**Notes:**
- `search` covers the user's own library only. For Apple's full catalog, use `catalog(action="search")`.
- "No songs found in library" means the song isn't owned. It is not a sign-in problem.

## catalog

| Action | Key parameters |
|---|---|
| `search` | `query`, `types` (`songs`, `albums`, `artists`), `limit` (default 15), `offset` |
| `resolve` | `tracks` (a JSON array of `{"name","artist"}`, or newline-separated), or `isrcs` (comma-separated, exact matches, 25 per request); `max_tracks` (default cap 25) |
| `album_tracks` | `album`, `artist` |
| `album_details` | `album`, `artist` |
| `song_details` | `song_id` |
| `artist_details` | `artist` |
| `genres` | (none) |
| `suggestions` | `term` (search-as-you-type) |

**About `resolve`:**
- It writes nothing.
- Its confidence values are `exact`, `partial`, `fuzzy` and `id` (the input was already a catalog ID).
- It costs one request per name-matched track. ISRC lookups cost one request per 25.
- If it reports throttling, the unresolved remainder is *unknown*, not absent.

## discover

| Action | Key parameters |
|---|---|
| `recommendations` | `limit` |
| `heavy_rotation` | `limit` |
| `personal_station` | (none) |
| `charts` | `chart_type` (`songs`, `albums`, `playlists`), `storefront`, `limit` |
| `top_songs` | `artist` |
| `similar_artists` | `artist` |
| `song_station` | `song_id` |

All of these are read-only and need the sign-in.

## playback

| Action | Key parameters |
|---|---|
| `play` | `track`, `playlist`, `album`, `artist`, `url` (music.apple.com), `shuffle`, `add_to_library` |
| `control` | `control` (`play`, `pause`, `playpause`, `next`, `previous`, `stop`, `seek`), `seconds` |
| `now_playing` | (none) |
| `settings` | `volume` (0–100), `shuffle_mode`, `repeat` (`off`, `one`, `all`) |
| `reveal` | `track_name`, `artist` (shows a library track in Music.app) |
| `airplay` | `device_name` |

At `api` level, playback uses Music.app on the Mac.

## config

| Action | Use |
|---|---|
| `status` (or `auth-status`) | Sign-in state, permission level and macOS permissions |
| `info` | Version, level and preferences |
| `list-storefronts` | Region codes |
| `audit-log` | Recent write actions (read-only view) |
| `set-pref`, `clear-tracks`, `clear-exports`, `clear-audit-log`, `logout`, `reset` | **Only when the user explicitly asks.** These change settings or erase data. |

## Passing tracks

`playlist(action="add")` and `library(action="add")` take a single `track` parameter, which accepts batches in any of these forms:

- one name, or one catalog ID (a number such as `1440857781`, which pins the exact edition)
- a JSON array of IDs or names: `'["1440857781","1440857790"]'`
- a JSON array of objects: `'[{"name":"Idol","artist":"YOASOBI"}]'`
- a comma- or newline-separated list. Avoid this when titles contain commas.

Prefer catalog IDs from `resolve` or `discover`. They avoid wrong-edition matches, and the add makes no extra search requests.

## Not available at `--level api`

- The `queue` tool (Up Next) and the Safari or Chrome web players. These need `--level web`.
- Clicking inside Music.app. This needs `--allow-ui`.
- Signing in from the assistant (`config(action="signin")`). Instead, the user signs in at music.apple.com in Safari, turns on Develop → Allow JavaScript from Apple Events, and runs `<applemusic-mcp folder>/.venv/bin/applemusic-mcp login` in Terminal. They turn the setting off again afterwards.

If a request needs one of these, say so and leave it. The user chose the level.
