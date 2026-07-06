# AI Usage

I used Claude in two ways during this project, both for understanding rather than for guessing at bugs.

First, during orientation, I gave it the service files and the README and asked it to summarize what each module was responsible for and to trace the data flow for adding a shared song to a playlist. That helped me build the codebase map faster and confirm how routes delegate to services. I read the files myself alongside its summary to make sure the description matched the actual code.

Second, during debugging, I used it to sanity-check things I'd already found by reading the code. For Issue #1, once I'd narrowed the problem to a date comparison, I confirmed that Python's `datetime.weekday()` returns 6 for Sunday, which verified why the streak reset only on Sundays. For Issue #4, I compared the two similar functions (`add_to_playlist` and `rate_song`) and used it to confirm the structural difference was a missing notification call, not a broken one.

In every case I found the suspicious code myself first and verified the diagnosis by reading the code, rather than asking the AI to locate the bug blind. The root causes and fixes are based on my own tracing through the call chains.

# Mixtape Codebase Map

## Main Files

- **`app.py`** — the Flask app factory (`create_app`). Sets up the database, initializes SQLAlchemy, registers the four route blueprints (songs, playlists, users, feed), and creates the tables on startup.
- **`models.py`** — all the SQLAlchemy models: `User`, `Song`, `Tag`, `ListeningEvent`, `Rating`, `Playlist`, `Notification`, plus three association tables (`friendships`, `song_tags`, `playlist_entries`). Each model has a `to_dict()` for turning it into JSON.
- **`routes/songs.py`** — endpoints for searching songs, viewing a song, rating a song, and recording a listen. Hands the actual work off to `search_service`, `notification_service`, and `streak_service`.
- **`routes/playlists.py`** — endpoints for creating a playlist, viewing it, listing its songs, and adding a song to it. Delegates to `playlist_service` and `notification_service`.
- **`routes/users.py`** — endpoints for a user's profile, streak, and notifications, plus marking a notification read. Uses `streak_service` and `notification_service`, and queries `User` directly for the profile.
- **`routes/feed.py`** — endpoints for "friends listening now" and the activity feed. Delegates to `feed_service`.
- **`services/streak_service.py`** — the listening-streak logic: records a `ListeningEvent` and updates the user's streak based on whether they listened on consecutive days.
- **`services/feed_service.py`** — builds the "friends listening now" feed (recent events in the last 24 hours, one per friend) and the general activity feed (most recent events, no time filter).
- **`services/search_service.py`** — searches songs by title/artist (case-insensitive) and fetches a single song by ID.
- **`services/notification_service.py`** — creates and retrieves notifications. Also owns two actions that create notifications as a side effect: `add_to_playlist` (adds a song and notifies the original sharer) and `rate_song` (saves a rating).
- **`services/playlist_service.py`** — creates playlists and fetches playlist info, a user's playlists, and a playlist's songs in order.
- **`seed_data.py`** — fills the database with test data: users, friendships, songs (this is the only place `Song.shared_by` gets set — there's no route for sharing a song), playlists, listens, ratings, and notifications.

## Data Flow: Adding a Shared Song to a Playlist → Notification

There's no "share" endpoint here. A shared song is just a `Song` row with `shared_by` set to whoever shared it (only created in `seed_data.py`). The flow that actually acts on a shared song and fires a notification is a friend adding it to a playlist:

1. Client sends `POST /playlists/<playlist_id>/songs` with `{"song_id": ..., "added_by": ...}`.
2. `routes/playlists.py: add_song()` pulls `song_id` and `added_by` from the body, returns 400 if either is missing, then calls `notification_service.add_to_playlist(...)`.
3. `notification_service.add_to_playlist()` looks up the song, the user, and the playlist (raising `ValueError` if any is missing), adds the song to the playlist if it's not already there, and commits. Then it compares `song.shared_by` to `added_by`. If they're different (someone other than the sharer added it), it calls `create_notification(...)`.
4. `create_notification()` builds a `Notification` row for the original sharer, adds it, and commits.
5. Two writes happen: one row in `playlist_entries` (linking playlist and song) and one in the notification table.
6. The route returns `{"message": "Song added to playlist"}` with status 201.

To read that notification later: `GET /users/<user_id>/notifications` → `routes/users.py` → `notification_service.get_notifications()`, which queries notifications by user (and unread if asked), newest first.

One thing I noticed: `notification_service.rate_song()` follows the same "look up song, look up user, write to DB" shape but never calls `create_notification`. That looks like Issue #4 — no notification fires when a friend rates a shared song.

## Patterns I Noticed

- **Routes are thin.** Every route does the same thing: pull data from the request, check for missing fields (400 if so), call one service function, and turn the result or a caught `ValueError` into a JSON response. Routes don't hold business logic — the one exception is `get_user()`, which queries `User` directly since there's nothing to delegate.
- **Services do all the real work and all the database access.** Every service function talks to `db.session` directly and returns either a model or already-serialized data.
- **Errors are raised as `ValueError` and caught at the route.** Services never build HTTP responses themselves — they raise `ValueError` for "not found" or bad input, and each route wraps the call in try/except to turn that into a 404 or 400. Keeps the services testable without Flask.
- **Services can call each other.** `notification_service.add_to_playlist()` pulls in the playlist logic and model directly (with a local import to avoid circular imports), since that action spans both playlist membership and notifications.
- **Models are just data.** `models.py` has no logic beyond relationships and `to_dict()`. All the rules (streak math, dedup, notification triggers, search) live in `services/` — which matches the README saying the bugs live in the services layer.
- **IDs are UUID strings everywhere.** Every primary key is a 36-char string, and the association tables use composite keys (like `playlist_entries` keyed on playlist + song, with a `position` column for ordering).

# Root Cause Analysis

## Issue #1 — My listening streak keeps resetting

**How I reproduced it:** The bug report said streaks reset on their own. Looking at the seed data and the streak logic, I traced that the reset happens specifically on Sundays: a user who listened yesterday and listens again today should have their streak go up, but if today is a Sunday it drops back to 1 instead.

**How I found the root cause:** I started in `routes/songs.py` at the listen endpoint, which calls `streak_service.record_listening_event()`, which calls `update_listening_streak()`. Reading that function line by line, the streak-increment branch stood out: `elif days_since_last == 1 and today.weekday() != 6:`. That extra `and today.weekday() != 6` had nothing to do with the streak rules described in the docstring, which made me confident it was the cause and not just a suspicious-looking line.

**The root cause:** Python's `datetime.weekday()` returns 6 for Sunday. The increment branch only ran if the last listen was yesterday AND today was not Sunday. So on any Sunday, a perfectly valid consecutive-day listen failed that condition, fell through to the `else` branch, and reset the streak to 1. The streak rules never mentioned Sunday at all, so this condition should never have been there.

**My fix and side-effect check:** I removed the `and today.weekday() != 6` so the branch is just `elif days_since_last == 1:`. Now a consecutive-day listen increments regardless of the day. I checked the other branches: the "already listened today" (`days_since_last == 0`) and "gap of more than a day" (`else`) cases are untouched and still behave correctly, so removing the Sunday condition doesn't affect them.

---

## Issue #4 — I got notified when a friend added my song to a playlist but not when they rated it

**How I reproduced it:** The report said adding a shared song to a playlist notifies the original sharer, but rating that song does not. Comparing the two service functions confirmed it: `add_to_playlist()` creates a notification, `rate_song()` doesn't.

**How I found the root cause:** I traced the rate flow from `POST /songs/<id>/rate` in `routes/songs.py` down to `notification_service.rate_song()`. That function saves the rating and returns, but never calls `create_notification()`. I compared it side by side with `add_to_playlist()` in the same file, which does call `create_notification()` for the sharer. The structural difference between the two — same "look up song, look up user, write to DB" shape, but one fires a notification and the other doesn't — made the cause obvious.

**The root cause:** `rate_song()` was simply missing the notification step. It handled saving the rating correctly but never notified the song's original sharer, so the "your song was rated" notification never got created. It wasn't a typo or a broken call — the code to fire the notification just wasn't there.

**My fix and side-effect check:** After the rating is committed, I added a `create_notification()` call that notifies `song.shared_by`, but only when the rater isn't the sharer (`if song.shared_by != user_id`), matching the same guard `add_to_playlist()` uses so you don't notify yourself about your own action. I checked that the rating save itself is unchanged (both the new-rating and update-existing-rating paths still work) and that `get_notifications()` picks up the new notification type correctly since it doesn't filter by type.

---

## Issue #5 — The last song in a playlist never shows up

**How I reproduced it:** The report said the final song in any playlist is missing. Looking at a seeded playlist's songs versus what `get_playlist_songs()` returns, the returned list is always one shorter, always missing the last one.

**How I found the root cause:** I traced `GET /playlists/<id>/songs` from `routes/playlists.py` to `playlist_service.get_playlist_songs()`. The query itself looked correct — it joins the playlist entries and orders by position. The problem was the very last line: `return [song.to_dict() for song in songs[:-1]]`. The `[:-1]` slice drops the last element of the list. The function's own docstring says it "returns all songs in the playlist," which directly contradicts the slice, so I was confident that was it.

**The root cause:** The list comprehension sliced the songs with `[:-1]`, which excludes the last item. The database query returned all the songs in the right order, but the slice threw away the final one before returning, so every playlist appeared to be missing its last song.

**My fix and side-effect check:** I removed the `[:-1]` so it returns `[song.to_dict() for song in songs]` — the full ordered list. I checked that ordering still works (the `order_by(asc(position))` is untouched) and that an empty playlist still returns an empty list rather than erroring, so the fix doesn't introduce a boundary problem on the other end.

![alt text](image.png)