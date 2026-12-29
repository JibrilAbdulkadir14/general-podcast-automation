# Tech & Life Pods — 8 podcast sync

This repository runs `Podcast Playlist Sync` automatically using GitHub Actions
(`.github/workflows/sync.yml`) in Calgary time (`America/Edmonton`):

- **4:37 AM and 4:37 PM:** Lightweight read-only check of the playlist and each configured show's latest episode.
- **5:37 AM and 5:37 PM:** Live sync and newest-first sorting pass (runs after a successful check when Spotify is not in cooldown; GitHub scheduled jobs can run late).

## How it works

- Adds unplayed and partially played episodes from all eight configured shows, prepending newly added episodes newest-first at the top of the playlist.
- Removes managed episodes Spotify reports as fully played.
- Detects and repairs duplicate managed episodes.
- Leaves unrelated playlist content unchanged.
- Scans all catalog pages, fails safely when playback state is unknown,
  and rereads the saved playlist to verify the result.
- Performs bounded newest-first sorting across all shows (at most 20 reorder moves per sync, reporting progress cleanly without failing when more moves remain).
- Uses the repository's encrypted `SPOTIFY_REFRESH_TOKEN` secret and
  the dedicated Spotify app Client ID. No secret is stored in code.

## How to deploy

Upload `podcast_sync.py`, `podcast_config.json`, and `README.md` to the ROOT of
`JibrilAbdulkadir14/general-podcast-automation` on the `main` branch, replacing
existing files. Do not upload the enclosing ZIP as a file.

Under Actions > Podcast Playlist Sync, choose Run workflow. Check `dry_run`
for a preview, or UNCHECK it to do the live sync. The scheduled run is live.

## Configured shows

1. Office Drama
2. soju with sarah
3. Half Past Chai
4. Stronger, Together by Holly Brooks
5. Killer Instinct
6. Clock In with Emily Durham
7. Seamossgirlies
8. The Health Cafe with Vanessa Tiiu

The existing check and sync times remain unchanged.

## Shared Spotify API cooldown (12 hours)

WTJ, Tech & Life Pods, and Politics share one unified **12-hour** cooldown
before any scheduled or manual Spotify check/sync (matching the 12-hour
cooldown used by `youtubers-auto-saver`, `wtj-collections`, and
`british-and-running-collection`):

- **12-hour cap (`43,200` seconds):** A long HTTP 429 (or exhausted short retry)
  immediately pauses the run cleanly (warning annotation, exit `0`) and records
  a 12-hour recovery deadline (capping multi-day `Retry-After` headers to 12 hours).
  A post-run step publishes that Unix timestamp as a named GitHub Actions artifact.
- **Authenticated cross-repo check:** Before touching Spotify, `shared_cooldown.py`
  queries artifact metadata across all three podcast repositories using
  `GITHUB_TOKEN` (with unauthenticated fallback and 5xx retries so shared
  runner IPs do not falsely defer) and honors any active 12-hour deadline or
  optional `SPOTIFY_COOLDOWN_UNTIL` repository variable.
- **No overlapping scheduled runs:** Scheduled runs check whether a sibling
  podcast repository currently has a scheduled/manual run in progress and defer
  safely if so. Manual runs include an `ignore_cooldown` override input when
  explicitly needed.
- **Offline push preflight:** Push-triggered preflight runs execute unit tests
  only and never contact Spotify or publish cooldown markers.


## Automatic playlist capacity cleanup

The existing scheduled sync (never the read-only check) retires the oldest 1,000 distinct podcast episodes by release date at 9,000 episodes, preserving all other items in the capacity action. The normal played-episode cleanup and newest-first sync continue separately. If metadata is missing, duplicated or ambiguous, the capacity action defers rather than guessing. Additions are capped at the threshold; a fixed pending batch is saved in the existing workflow cache before deleting and independently verified. Retired episode hashes prevent ordinary catalog scans from re-adding them while the cache is retained. GitHub caches can expire or be deleted; preserve this state and do not manually delete the cache. The report shows usage and free space against the 8,000 target and remaining headroom until 9,000. No credentials or raw episode IDs are logged or committed.
