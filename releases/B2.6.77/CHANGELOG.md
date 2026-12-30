# HakoSpace B2.6.77

Release date: 2026-12-30 (UTC)

This pre-release builds on B2.6.76-pre; the current stable release is still B2.6.70. **After the server is updated, every user is asked to accept the Privacy Policy again.** Admins with the right permission can now query and browse the server database from the settings. Channels with many unread messages open at the first unread one, and long conversations keep following new messages. Servers that use Anthropic with the old default model get a working default again. This version also contains security fixes for OBS (WHIP) streaming, AI error messages and audio sharing in the Linux desktop app, so we recommend updating both the server and the desktop app. Before updating, read the notes at the end.

## Important: updated Privacy Policy

- **Every user has to accept the Privacy Policy again.** (#598) The self-hosted Privacy Policy moves to the 2026-12-24 version, which is a material change. After the server is updated, every user sees the consent dialog on their next connection and must accept to continue. The EULA is unchanged and needs no new acceptance.
- **What changed.** It discloses the database console: members with the **Query database** permission can query and browse the server database, including channel messages and forum posts, private channels included. They can see who sent direct messages to whom and when, but not the content of direct messages, and no credentials. It also describes how email addresses, the banned word log, notification records, screen share statistics, link preview data and server logs are handled, and three outbound connections: STUN, the mail service the operator sets up, and link previews.
- Read it: [Privacy Policy](https://hakospace.com/legal/archive/2026-12-24/privacy/)

## Security

- **Removing someone who can stream with OBS.** (#616) When you remove a person or a group from the allowed publishers in a channel's permission panel and someone loses the right to stream because of it, the server now replaces the channel's WHIP token and ends the running stream. The panel shows the new token and says "Publishing access was removed, so the WHIP token was replaced and any running stream was ended. Everyone else who can still publish needs to copy the new token again and update OBS." If everyone removed can still stream another way, for example through a group, nothing changes. If WHIP is off for the channel, the old token stops working, and turning WHIP on again creates a new one.
- **AI error messages.** (#599, #607) When a request to the AI provider fails, members now get a fixed message, for example "❌ The AI request failed (HTTP 404). If it keeps failing, contact the server admin.", instead of the provider's own text. Existing invite codes in error messages show as `[REDACTED]` in the **AI Usage Log**, older entries included, and are no longer written to the server log. Error messages already sent to members stay as they are, and server log files and backups made before the update aren't changed.
- **Audio sharing in the Linux desktop app.** (#588) Sharing the audio of an app or the system no longer creates a virtual microphone (`Hako_App_Audio`) that everything on the computer can see. The audio now goes only to the server tab that is sharing. **Update the Linux desktop app to get this.**

## Messages

- **Channels with many unread messages.** (#617) Opening a channel with unread messages now stops at the first unread one, with the "new messages" line above it, and marks messages as read only as far as they were loaded on screen. Before, a channel with many unread messages could jump to the newest one and mark everything as read. The same goes for reconnecting and for coming back to a channel with new unread messages. A channel you've never opened still opens at the newest message.
- **Long conversations keep following.** (#592) After more than 1,500 messages in a channel or direct message, the view stopped following new messages, and in direct messages the last few could be missing from the screen. Both are fixed.
- **Jump to latest.** (#592, #611) When you scroll up in a channel or direct message, a **Jump to latest** button appears at the bottom right. It takes you to the newest message and keeps following from there. It's also there when a channel opens in the middle of its history because of many unread messages.
- **Reading older messages.** (#611) Scrolling down through older messages loads one page at a time instead of carrying you all the way to the newest message. In a direct message with more than 1,500 messages, scrolling up can load the oldest messages again.

## Database console

- **A page for database queries.** (#593) **Developer Tools** → **Database** in the settings is the page for the read-only database queries introduced as an API in B2.6.76-pre. You need the **Query database** permission; **Administrator** includes it.
  - The table list shows columns, types and indexes, and marks what is hidden from queries or from browsing.
  - **Query** has an SQL editor with completion for table and column names. Run a statement with **Run** or Ctrl/Cmd+Enter; a running query can be cancelled. If a statement is refused, the page says why.
  - **Browse data** shows a table in pages of 50, 100 or 200 rows, with sorting and one filter. Hidden, empty, cut-off and binary values are marked, and every cell can be copied.
  - Every query and every browse is recorded in the audit log with the full SQL. Don't put passwords or tokens into a query.
- **Values are shown as stored.** (#610) Date and time columns show the text that is in the database, without reformatting, and columns declared as `boolean` show the stored number. A value you copy from the page finds the same row when you filter by it.
- **Audit log names.** (#593) The audit log tab now shows names for many actions instead of their internal codes, in the list and in the filter.

## AI bot

- **New default model for Anthropic.** (#594) The default Anthropic model is now `claude-sonnet-5-6`. The previous default, `claude-sonnet-4-20250514`, was retired by Anthropic, so servers that still used it got errors. When the updated server starts, a stored model that is still the old default is cleared, so the server uses the provider's default now and after later updates. Any other model you chose stays as it is.
- **Longer replies.** (#594) The default for **Max Tokens** goes from 4096 to 8192, which includes the tokens a model uses for thinking. If the old default model was cleared and the limit was still 4096, it's raised too. Requests to Anthropic may now take up to 5 minutes, and if the model uses up the limit before writing anything, you get an error message instead of no reply.
- **Settings that weren't saved say so.** (#600, #612) If saving an AI setting fails, the switch goes back to the value on the server and a message explains it. Before, a switch such as **Allow Sudo** could look off while it was still on. An empty key field, or text added after the `********` mask, is no longer reported as saved. A bot name that a member already uses as their username is refused with an explanation.
- **Remove key.** (#612) A new **Remove key** button next to each saved API key deletes it, after asking first. If the key belongs to the provider in use, the AI stops answering new messages.
- **Clearer descriptions.** (#595, #597) The **AI Usage Log** page now says that the log doesn't keep its own copy of what members send to the AI, but may keep provider error messages and tool call details, which can include message text. **Deny data collection (OpenRouter)** now says that it only routes to providers that don't train on prompts, and that providers may still retain them. These replace what the notes for B2.6.49 and B2.6.50 said; how the features work hasn't changed.

## Channel permissions

- **Switching channels while saving.** (#608) If you open another channel's permission panel while a change is still being saved, the settings, WHIP token and lists of the first channel no longer show up in the second one or get saved to it.
- **Errors are shown.** (#608) When saving a setting or loading a list fails, the panel says so, and a list that couldn't be reloaded has a **Retry** button. The audio bitrate accepts whole numbers from 8 to 320 only.

## Desktop app

- **Electron 45.8.2.** (#613) The desktop app now runs on Electron 45.8.2 (Chromium 156).
- The Linux change to audio sharing is described under Security.

## For developers and integrations

- `PUT /api/settings` answers `400` for an API key that is empty (`AI_KEY_EMPTY`) or still contains the mask (`AI_KEY_MASKED`). Before, it answered `200` without saving. To remove a key, send `"remove": true`. A bot name that is already taken answers `409` `BOT_NAME_TAKEN`. (#612)
- `POST /api/admin/ai-test-connection` answers `400` `AI_KEY_MISSING` when there is no key to test; before, the code was `BAD_REQUEST`. (#612)
- `DELETE /channels/:id/whip-publishers/:user_id` and `DELETE /channels/:id/whip-publisher-groups/:group_id` now answer `200` instead of `204`, with `whip_token_replaced`. When it's `true`, `whip_token` has the new token, or an empty string if WHIP is off. A replaced token also adds a `regenerate_whip_token` entry to the audit log. (#616)
- When a `SUBSCRIBE` is refused, the `details` of the `ERROR` include `op: "SUBSCRIBE"`. (#617)
- Refused database queries include a `reason` in `details`. Status codes and error codes are unchanged. Columns declared as `boolean` are now returned as numbers, and date and time values as the stored text. (#593, #610)
- The protocol version is unchanged.

## Known issues

- The new audio sharing in the Linux desktop app has only been checked with automated tests so far, not on a real desktop. It needs a version of PipeWire whose `pw-record` has the `--raw` option; without it, sharing works but has no sound, and the app doesn't tell you. (#588)
- The WHIP token is replaced only when you remove someone in the channel's permission panel. If someone loses the right to stream in another way, for example by leaving a user group, press **Regenerate Token** in the panel; that also ends the running stream. (#616)
- If you leave a channel halfway through its unread messages and come back while nothing new has arrived, it opens at the newest message and counts the rest as read. About 20 messages below the visible part of the screen also count as read. (#617)
- While you're reading older messages, new messages and edits that arrive can be missing or outdated after **Jump to latest**. Switch to another channel and back, or reload the page. (#611)
- When messages arrive very quickly in a direct message, the view can stop following. Press **Jump to latest**. (#592)
- In the AI settings, a limit that isn't a whole number, or a key made up only of spaces, is still reported as saved. If the server saved a change but its answer got lost, the switch shows the old value; reload the page to check. (#600, #612)
- In the **Database** tab, pressing Esc in the SQL editor closes the settings, and the statement and its result are lost. Tables you created yourself with `WITHOUT ROWID` can't be browsed; use **Query** for them. (#593)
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

- Update the server and the desktop app. Most changes are in the server and the web client, which the server provides to browsers and the desktop app. The desktop app has two changes of its own: Linux audio sharing and Electron 45.8.2. The game HUD and the HakoCap screen capture engine have no changes of their own since B2.6.76-pre.
- After the server is updated, reload web pages and desktop app windows that were already open so they get the new web client.
- **Privacy Policy.** Let your members know that they will be asked to accept it again. Give the **Query database** permission only to people who may read private channels.
- **AI model and token limit.** If you use the AI bot and had left the model empty yourself, the token limit isn't raised automatically; we recommend setting **Max Tokens** to 8192. If you chose your own model, nothing changes.
- **Scripts that change settings.** Scripts that clear an API key by sending an empty value to `PUT /api/settings` must now send `"remove": true` (see "For developers and integrations").
- **Database queries.** The requirements are the same as in B2.6.76-pre: the database must be in WAL mode, `DB_PATH` must not include `vfs=`, and a query uses up to about 190 MiB of extra memory. If a reverse proxy or web application firewall in front of the server blocks requests that contain SQL, allow them for `/api/admin/db/`.
- There are no changes to the database structure. The two AI settings above may be changed on the first start.
- Dependency updates in the server: gin-contrib/cors 1.7.12. The Docker image uses newer builds of its base images.
- If you build from source, use Go 1.27.5 or later, and run `npm install` in `frontend/` before building the web client; it applies a fix to one of its libraries.
- Docker image: `ghcr.io/hakospace/hako:B2.6.77-pre`, also tagged `:pre`.
