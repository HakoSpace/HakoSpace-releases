# HakoSpace B2.6.76

Release date: 2026-12-23 (UTC)

This pre-release builds on B2.6.75-pre; the current stable release is still B2.6.70. It contains security fixes for servers, including a newer version of the SQLite database engine built into the server, so we recommend updating the server soon. Clicking a forum mention notification now opens the post, the backup section in the admin panel says what went wrong, and picking another microphone during a call takes effect right away. Voice calls and screen sharing hold up better through short network drops. The desktop app has a right-click menu for text, and shortcuts combined only with Shift now work only while HakoSpace is focused. Admins can query the server database read-only through a new API; the settings page for it comes in a later version. Before updating, read the notes at the end: delete old six-character invite codes, and forum rate limits saved as 0 now count as 1.

## Security

- **SQLite 3.55.0.** (#560) The database engine built into the server is updated from SQLite 3.45.1 to 3.55.0, which fixes known SQLite security issues, including CVE-2025-6965.
- **Invite codes in the audit log.** (#580) Invite codes created by the AI assistant before 2026-10-25 were written in full to the audit log. Each start of the updated server replaces them with `[REDACTED]`; the time, who did it and the details stay. **Delete the old six-character invite codes** in the invite code list, and create a new one if you still need it: they may have been seen. This version doesn't disable them for you.
- **Invite codes in the AI Usage Log.** (#586) Tool calls and turn details in the **AI Usage Log** now show existing invite codes as `[REDACTED]`, older entries included, and the server log no longer records the arguments of AI tools. Server log files and backups made before the update still contain them.

## Forums

- **Mention notifications open the post.** (#562) Clicking a forum mention in the notification list now opens the post you were mentioned in; a mention in a reply opens the post it belongs to. If the post was deleted, you can no longer see it, or it fails to load, you stay on the post list with "Couldn't open the post you were mentioned in. It may have been deleted or you can no longer see it, or the connection failed." Mentions from before the update still open the post list.
- **Rate limits are at least 1.** (#583) The three rate limit fields in a forum's settings must now be at least 1. An empty field or 0 can't be saved, and the dialog says the value is below the server floor. Before, a limit could be saved as 0, for example by clearing the field, after which replies in that forum failed or could stop the server.
- **Two admins editing at once.** (#583) When two admins save a forum's settings at about the same time, the second one now gets "Conflict: another admin has modified these settings" instead of silently overwriting the first. Rate limit settings are checked the same way. Close and reopen the dialog to load the latest settings.

## Voice and calls

- **Changing the microphone during a call.** (#585) Picking another microphone in the settings during a call now switches to it right away. Before, the settings showed the new microphone while the old one kept recording, and unplugging the old one left the others hearing nothing. Choosing **Default** again uses the current system default and follows it. If the chosen microphone can't be opened, you keep the one you had, see "Selected microphone is not available." once, and the app keeps trying quietly every 2 seconds. If your saved microphone isn't plugged in, the settings show it as an entry you can't pick.
- **Short network drops in a call.** (#578) If your connection to the server drops for a few seconds while you stay in voice, and someone turns on their camera or starts sharing in that moment, you now get the change after reconnecting. Before, the call could drop you about 30 seconds later.
- **Direct message calls after a reconnect.** (#575) A reconnect during a direct message call no longer empties the call's member list. In the desktop app, a share you're watching in the game HUD stays open, and the HUD's call list no longer goes empty.
- **People who lose their connection.** (#565) When the voice server closes the connection of someone who dropped, for example someone sharing their screen who loses the network for 30 to 40 seconds, the others now see them leave and their share tile disappears, instead of an empty tile staying behind.
- **Leaving voice cleanly.** (#570) Leaving voice, switching channels or rejoining at the moment someone's audio starts playing no longer leaves their audio behind from the earlier connection.

## Screen sharing

- **Audio shared with your screen.** (#582) Sound shared with your screen, such as a game or a video, is now always sent at 128 kbps. The voice channel's bitrate setting applies to microphones only. Before, starting a share applied the channel's bitrate to the shared sound too.
- **Stopping a share.** (#564) When you leave voice, or the server stops your share, for example because you stopped it with the same account in another tab, the capture now really stops: the sharing indicator goes off and you can share again. In the Windows desktop app, capturing application audio stops as well.
- **Starting a share during a network drop.** (#587) If the network drops for a moment just as you press Share, the share no longer stops itself 10 seconds later with a timeout; after reconnecting, the app checks with the server that it started. If the request can't be sent at all, "Screen sharing could not start" appears right away instead of after 10 seconds.
- **OBS streams after a reconnect.** (#584) A short reconnect no longer closes an OBS (WHIP) stream you're watching, so the picture and sound stay and you don't have to open it again. Pressing **Click to Load** while disconnected no longer gets stuck; you can press it again after reconnecting.
- **Native screen sharing in the desktop app.** (#572) In the desktop app's native screen sharing (HakoCap), a late timeout or stop request from an earlier share no longer ends the share you have now. Each person shares from one source at a time: starting a share from the browser closes a native share that is still connected, and while you're sharing from the browser, a native share is refused and the desktop app uses the browser share instead.

## Desktop app

- **Right-click menu for text.** (#573) Text boxes now have **Cut**, **Copy**, **Paste** and **Select All** on right-click, and selected text has **Copy**. The app's own right-click menus, for messages, channels and members, are unchanged. Each item works on the part of the window you right-clicked, the built-in browser included. Opening the menu releases push-to-talk if you're holding it. On macOS the menu also offers spelling suggestions.
- **Shortcuts with only Shift work in the app only.** (#571) Shortcuts combined only with Shift, such as `Shift+M`, now work only while HakoSpace is focused. Before, typing a capital letter in another app could trigger them. Combinations with Ctrl, Alt or Super still work both in the app and in the background. **After updating, existing Shift-only shortcuts no longer work in games or other apps**; to use one in the background, bind it with Ctrl, Alt or Super instead. Push-to-talk on a single key or a Shift-only combination works in the app only; on Windows and X11 the app still detects when you release the key in the background, so your microphone doesn't stay open. The shortcut descriptions in the settings are rewritten to match.
- **Electron 45.8.0.** (#543, #569) The desktop app now runs on Electron 45.8.0 (Chromium 156), which includes security fixes.

## Server and admin panel

- **Backup errors are shown.** (#563) In **Server Settings** → **Dashboard** → **Backup**, when creating, listing, downloading or deleting a backup fails, the section now says why, for example "Couldn't create the backup. Look at the backup list before trying again." Deleting a backup asks first, with its file name. Creating, downloading and deleting run one at a time. If the server can't read the backup folder, the list says it couldn't load instead of looking empty.
- **One update or restart at a time.** (#581) Once applying an update or a restart has started, pressing **Download Update**, **Apply Update** or **Restart** again does nothing until the server is back, and the page says "Nothing was done: the server is already installing an update, restarting or shutting down." On Windows setups that need a manual restart, **Restart** still shows the manual restart message as before.
- **Terminal.** (#576) In the **Terminal** tab of the server settings and on `/terminal`, the first right-click now opens a menu: the desktop app's menu, or the browser's own. Links in the terminal open only with a left click; links the program marks as hyperlinks still ask first and open only http and https addresses.
- **Database queries for admins.** (#541, #560, #577) A new permission, **Query database** (in the **Server** category; **Administrator** includes it), allows read-only queries on the server database through the API. The page for it in the settings comes in a later version; see "For developers and integrations" below. It can't read password hashes, tokens, keys, invite codes, email addresses, server and channel setting values, the content of direct messages, or the audit log and banned word log. Browsing a table shows channel messages, private channels included. Every query and every browse is recorded in the audit log with the full SQL, and a result is returned only if that record could be written. Nobody gets it automatically except those who have **Administrator**.
- **Updates wait for database queries.** (#577) Applying an update first waits for a running database query to finish, for up to 15 seconds. If it doesn't finish, the update isn't applied and the page says "This attempt did not apply the update: a database console query or another update is still running."

## For developers and integrations

- New read-only database API, permission `query_database` (#541, #560, #577):
  - `POST /api/admin/db/query` runs one `SELECT`. Values it can't show are `null`, and the response has `has_redacted_reads: true`.
  - `GET /api/admin/db/schema` lists the tables and columns.
  - `GET /api/admin/db/tables/:name/rows` browses a table, with filters, sorting and pages.
  - All three answer with `Cache-Control: no-store`. Queries run one at a time, for up to about 6.5 seconds. A query with more than 100 columns is refused with `too_wide`, and a `printf` or `format` result over 256 KiB answers `400` `too_big`. While an update is being applied, new queries answer `503` `DB_CONSOLE_UPDATING`.
  - A query is refused if `natural` or `using` appears anywhere in it, even inside a string or a comment. A value over 256 KiB can't be read. A query that is already running when the permission is revoked still returns its result. Pages of a table can repeat or miss rows if the data changes between them.
- Forum mention notifications carry the post's `post_id` in `metadata`. (#562)
- Forum settings and forum rate limits have an integer `version`. Saving accepts `if_version` as well as `if_unmodified_since`; when either is given and doesn't match, the answer is `409`, with `server_version` and `client_version` in `details`. Each rate limit must be at least 1, or the answer is `422`. (#583)
- `GET /api/admin/backups` answers `500` `INTERNAL_ERROR` when the backup folder exists but can't be read. Before, it answered with an empty list. (#563)
- Applying an update answers `409` `UPDATE_CONSOLE_BUSY` when a database query doesn't finish in time (#577). Download, apply and restart answer `409` `UPDATE_IN_PROGRESS` while an update or restart is already under way (#581).
- `DELETE /api/capture/screen/:channel_id/:session` finds the room from the channel in the URL and answers `204` once the stop is done, or `503` if it isn't done within 5 seconds. (#572)
- The protocol version is unchanged.

## Known issues

- A mention in a forum reply opens the post it belongs to, but doesn't scroll to the reply. (#562)
- If you close the settings while a backup is being created, you don't see whether it worked; open the backup section again and look at the list. (#563)
- In the desktop app, Shift with a key that doesn't type, such as F1 to F24 or Page Up, now also works only while HakoSpace is focused. (#571)
- In the desktop app, a right-click menu opened with the keyboard appears at the mouse pointer. (#573)
- In the desktop app, if the connection to the server drops just as you stop a share from the browser, native screen sharing is refused until you share once from the browser or join the voice channel again. (#572)
- After the voice server closes your connection and you join again, shares you hadn't opened may start playing. (#565)
- The "Selected microphone is not available." notice shows with the icon used for success. The microphone test in the settings keeps using the microphone that was selected when it started. (#585)
- A backup still includes the key the server uses to answer hakoHub's checks. Someone with the backup can't sign in or take over accounts with it; if a backup leaks, create a new hakoHub key in the admin panel. (#536)
- On Windows, creating a backup fails when the data directory is on a network (UNC) path. Stop the server and copy the files instead. (#536)
- In a forum's **All** list, new replies to posts that aren't on screen, for example beyond the first page, also count as read. While you have a post open, new replies to other posts in the same forum show as unread only after you reload. (#516)
- If a forum's posting settings change, or you're given the **Moderate messages** permission, while you have the forum open, open the forum again to update whether you can post. (#526)
- In the desktop app, if you hold the mouse button down on a copy button for more than 5 seconds before releasing it, nothing is copied and no message is shown; click it again. (#518)
- If the message you're replying to is deleted while you're disconnected, the reply quote may still be there after you reconnect, and sending is refused. Cancel the reply or reload the page, then send again. (#505)
- In the game HUD panel, if the images around the messages you're viewing add up to more than 128 MB, for example a dozen large GIFs without previews, the extra ones show as too large, and some of them may be downloaded again as you scroll. (#506)
- In the desktop app, if you stop a game HUD share within about a second of pressing Share, the screen picker can open over the game and stay there until you close it or choose something. (#491)

## Notes

- Update the server and the desktop app. Most changes are in the server and the web client, which the server provides to browsers and the desktop app. The desktop app has its own changes: the right-click menu, Shift-only shortcuts and Electron 45.8.0. The game HUD and the HakoCap screen capture engine have no changes of their own since B2.6.75-pre.
- After the server is updated, reload web pages and desktop app windows that were already open so they get the new web client. Forum settings dialogs opened before the update can still overwrite each other until they're reloaded.
- **Old invite codes.** Delete the six-character invite codes created before 2026-10-25 and create new ones if needed (see Security).
- **Forum rate limits saved as 0.** After the update, a limit saved as 0 counts as 1: a posting interval of 0 becomes 1 second (before, there was no wait), and a daily limit of 0 becomes one post a day. Check the rate limits of your forums after updating.
- **Database queries.** Queries run in a separate process started from the same server program, one at a time, and use up to about 190 MiB of extra memory; leave room for that if the container's memory is tight. If security settings such as seccomp, AppArmor, Windows application control or a process limit don't let the server start that process, queries answer `500`, while chat and browsing tables keep working. The database must be in WAL mode and `DB_PATH` must not include `vfs=`, or queries aren't offered. On Windows and macOS, after the server program is replaced by an update and before a restart, queries answer `503`; restart the server. If you go back to an older version, the **Query database** grants stay in the database and apply again when you update; revoke them first if you don't want that.
- Database changes: forum settings get a `version` column, added automatically on the first start.
- Dependency updates in the server: pion/webrtc 4.2.30, golang.org/x/crypto 0.62.0, golang.org/x/net 0.65.0 and golang.org/x/image 0.49.0.
- If you build the server from source, use Go 1.27.5 or later.
- Docker image: `ghcr.io/hakospace/hako:B2.6.76-pre`, also tagged `:pre`.
