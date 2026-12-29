# Tech & Life Pods — 8 podcast sync

This repository runs `Podcast Playlist Sync` automatically using GitHub Actions
(`.github/workflows/sync.yml`) in Calgary time (`America/Edmonton`):

- **4:37 AM and 4:37 PM:** Lightweight read-only check of the playlist and each configured show's latest episode.
- **5:37 AM and 5:37 PM:** Live sync and newest-first sorting pass (runs after a successful check when Spotify is not in cooldown; GitHub scheduled jobs can run late).

## How it works

- Adds unplayed and partially played episodes from all eight configured shows.
- Removes managed episodes Spotify reports as fully played.
- Detects and repairs duplicate managed episodes.
- Leaves unrelated playlist content unchanged.
- Scans all catalog pages, fails safely when playback state is unknown,
  and rereads the saved playlist to verify the result.
- Uses the repository's encrypted `SPOTIFY_REFRESH_TOKEN` secret and
  the Spotify app Client ID in `podcast_sync.py`. No secret is stored in code.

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

## Shared Spotify API cooldown

WTJ, Tech & Life Pods and Politics now check one shared cooldown before
any scheduled or GitHub Actions manual Spotify check/sync. A long HTTP 429
(or exhausted short retry) immediately stops the affected run and records
Spotify's Retry-After deadline in the local cache. A post-run step publishes
only that Unix timestamp as a named GitHub Actions artifact, even when the
Spotify step failed. The next workflow reads the public artifact metadata
from all three repositories and honors the latest active deadline. No extra
Spotify requests, new GitHub secret, credential, or listening data is shared.

During a cooldown, scheduled workflows may still appear in Actions, but their
Spotify steps are skipped with a clear deferred summary. If GitHub cooldown
metadata cannot be checked, the workflow defers rather than risk Spotify
requests. When the deadline has passed, the next normal scheduled read-only
check can run; scheduled writes still require a successful recent check.
The original schedules, short Retry-After handling, playlist audit and sorting
rules remain unchanged. An already-running job cannot be remotely cancelled
by this mechanism; any later invocation checks before starting Spotify access.
Keep the three repositories public for these unauthenticated metadata reads;
if their visibility changes, the guard will safely defer until access is restored.
Push-triggered preflight runs remain offline and do not publish cooldown markers.


## Automatic playlist capacity cleanup

The existing scheduled sync (never the read-only check) retires the oldest 1,000 distinct podcast episodes by release date at 9,000 episodes, preserving all other items in the capacity action. The normal played-episode cleanup and newest-first sync continue separately. If metadata is missing, duplicated or ambiguous, the capacity action defers rather than guessing. Additions are capped at the threshold; a fixed pending batch is saved in the existing workflow cache before deleting and independently verified. Retired episode hashes prevent ordinary catalog scans from re-adding them while the cache is retained. GitHub caches can expire or be deleted; preserve this state and do not manually delete the cache. The report shows usage and free space against the 8,000 target and remaining headroom until 9,000. No credentials or raw episode IDs are logged or committed.
