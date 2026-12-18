# HakoSpace B2.6.75

Release date: 2026-12-18 (UTC)

This pre-release builds on B2.6.74-pre; the current stable release is still B2.6.70. It contains two security fixes for servers, so we recommend updating the server soon: backups made in the admin panel no longer contain the server's secrets, and the links in verification and password emails are stored only as hashes. The notification list can now load older notifications, bots and the API can mention people in forum posts, and badge settings say what went wrong. Before updating, read the notes at the end: links in emails that haven't been used yet stop working, and backups made before the update no longer appear in the admin panel.

## Security

- **Backups no longer contain server secrets.** (#536) A backup made in **Server Settings** → **Dashboard** → **Backup** no longer includes the login signing key (`.env`), TLS private keys, the files set in `TLS_KEY` and `TLS_CERT`, the `certs/` folder, or the secrets the settings page hides (AI API keys, mail password, TURN secret, WHIP tokens). It still holds user data and password hashes, so store it securely. When you restore a backup, put `.env` and your TLS files back yourself, enter the AI API keys and mail password again, and turn WHIP back on in the channel settings; this creates a new token, so update it in your streaming software such as OBS. The TURN secret is created again automatically.
- **Email links are stored as hashes.** (#535) The server now stores only a hash of the links in email verification, password change confirmation and password reset emails, including reset links an admin creates. The links you receive work as before.

## Notifications and mentions

- **Older notifications.** (#530) The **Unread** tab of the notification list now shows every unread notification, not only those among the latest 50, so it matches the count on the bell. Both tabs have **Load more** at the bottom and show "No more notifications" when everything is loaded. If loading fails, the list says so and offers **Retry**.
- **At most 50 mentions per message.** (#531) A message can mention at most 50 people. A message with more isn't sent: it's marked as failed, with a note asking you to remove some @mentions and send it again. Before, there was no limit.
- **Mentions from bots and the API.** (#531) Forum posts and replies created by bots or through the API can now mention people, and those people get a mention notification if they can see the forum.

## Badges

- **Clearer badge errors.** (#532) If you pick a file that can't be a badge icon, the badge form says why and **Create** is disabled: the icon must be a PNG, JPG, GIF, WebP or SVG file, and a little under 2 MB at most. Before, the badge could be created without its icon. When creating, saving or deleting a badge fails, a message explains what happened instead of nothing appearing. If the server takes too long to answer, the message says it's unclear whether the change went through, and the buttons don't stay stuck. Saving a badge sends only the fields you changed, so it doesn't overwrite a change another admin just made, and the form can't be edited while a save is in progress.

## Screen sharing

- **LIVE markers after connecting.** (#529) When the server was slow to answer right after you connected, the LIVE marker next to a voice channel could briefly show an older screen sharing state. This no longer happens.

## Server

- **Database settings on every connection.** (#534) Foreign key checks, the busy timeout and the synchronous setting are now applied to every database connection the server opens. Before, they were set only on the first connection, so a connection the server reopened later ran without foreign key checks.

## For developers and integrations

- `POST /api/channels/:id/forum/posts` and `POST /api/forum/posts/:id/reply` accept `mentions`, a list of user IDs in the same form as over WebSocket. People who can see the channel get a mention notification (not the author, and each person once), and `CHAN_ACTIVITY` carries the mentions. (#531)
- A message can carry at most 50 mentions. Over REST, more answers `422` `INVALID` with `details.reason` `too_many_mentions` and `details.max`; over WebSocket, the send is refused with `VALIDATION_ERROR` and the same `details`. (#531)
- `GET /api/notifications` pages with a cursor: pass `before` with the `next_cursor` of the previous page; an invalid cursor answers `400` `INVALID_CURSOR`. Marking a deleted notification as read answers `404`. (#530)
- `SCREEN_SNAPSHOT_REQ` takes an optional `request_id` (1–64 characters from `A–Z`, `a–z`, `0–9`, `_` and `-`), and `SCREEN_SNAPSHOT` returns it unchanged. (#529)
- `GET /api/admin/backups`, `GET /api/admin/backup/download` and `DELETE /api/admin/backup` only see backups made by this version or later; older ones answer as if they don't exist. `POST /api/admin/backup` answers `500` with the reason when the data directory's layout is refused (see the notes). (#536)
- The protocol version is unchanged.

## Known issues

- Clicking a mention notification from a forum opens the forum's post list, not the post you were mentioned in.
- When creating a backup is refused, for example because of where the TLS files are, the admin panel doesn't show why, and it can look as if nothing happened. The reason is in the response to `POST /api/admin/backup`, which the network tab of the browser's developer tools shows. (#536)
- A backup still includes the key the server uses to answer hakoHub's checks. Someone with the backup can't sign in or take over accounts with it; if a backup leaks, create a new hakoHub key in the admin panel. (#536)
- On Windows, creating a backup fails when the data directory is on a network (UNC) path. Stop the server and copy the files instead. (#536)
- In a forum's **All** list, new replies to posts that aren't on screen, for example beyond the first page, also count as read. While you have a post open, new replies to other posts in the same forum show as unread only after you reload. (#516)
- If a forum's posting settings change, or you're given the **Moderate messages** permission, while you have the forum open, open the forum again to update whether you can post. (#526)
- In the desktop app, if you hold the mouse button down on a copy button for more than 5 seconds before releasing it, nothing is copied and no message is shown; click it again. (#518)
- If the message you're replying to is deleted while you're disconnected, the reply quote may still be there after you reconnect, and sending is refused. Cancel the reply or reload the page, then send again. (#505)
- In the game HUD panel, if the images around the messages you're viewing add up to more than 128 MB, for example a dozen large GIFs without previews, the extra ones show as too large, and some of them may be downloaded again as you scroll. (#506)
- In the desktop app, if you stop a game HUD share within about a second of pressing Share, the screen picker can open over the game and stay there until you close it or choose something. (#491)

## Notes

- Update the server. All changes are in the server and the web client, which the server provides to browsers and the desktop app. The desktop app, the game HUD and the HakoCap screen capture engine have no changes of their own since B2.6.74-pre.
- After the server is updated, reload web pages and desktop app windows that were already open so they get the new web client.
- **Email links stop working.** The first start of the updated server removes every email link that hasn't been used yet: verification emails from the last 24 hours, and password change confirmations and password reset links from the last hour, including reset links an admin created. Ask people to request a new one. This also happens if the update fails and the server rolls back automatically. Links created after the update don't work if you go back to an older version.
- **Old backups.** Backups made before this update still contain the server's secrets. The admin panel no longer lists, downloads or deletes them, and they aren't removed automatically: move or delete the old zip files in the data directory's `backup/` folder yourself. If you go back to an older version, move them out first, because older versions list them again and their new backups include the secrets again.
- **TLS files in a subfolder of the data directory.** If `TLS_KEY` or `TLS_CERT` points into a subfolder of the data directory, for example a certbot `live/` folder, creating a backup is refused. Keep these files outside the data directory or directly in it. A backup is also refused if `certs/` or `backup/` points to the data directory itself or above it.
- If your `DB_PATH` includes parameters such as `_fk=0`, `_busy_timeout` or `_sync`, the server now overrides them: foreign keys on, a 5-second busy timeout and synchronous `NORMAL`. (#534)
- There are no database schema changes.
- If you build the server from source, use Go 1.27.5 or later.
- Docker image: `ghcr.io/hakospace/hako:B2.6.75-pre`, also tagged `:pre`.
