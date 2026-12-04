# HakoSpace B2.6.70

Release date: 2026-12-04 (UTC)

This pre-release builds on B2.6.69; B2.6.62 is still the stable release. People on **Invisible** now appear offline to everyone else, forum posts and channel notes no longer silently overwrite someone else's edits, and the app recovers more reliably when many people reconnect at once, such as after a server restart. It also has security fixes for the server, including limits for the built-in TURN server and the reset-password page. All of these changes come with the server update; the desktop app has no changes apart from its version number.

## Security fixes

This version fixes several security issues in the server. We recommend updating. What changes:

- **Invisible means offline to others.** (#438) While you're on **Invisible**, other members now always see you as offline: in the member list, in the direct message list, in the AI assistant's answers, and in the online counts on the admin dashboard and the monument. Before, other members could sometimes tell that someone on **Invisible** was online. You still see yourself as **Invisible** on all your devices, and people in the same voice channel still see you there. Things others see you do directly, such as typing in a direct message or calling someone, still show that you're active.
  - The monument's online time, peak and peak time now count only people who are visible, so they start again from zero after the update. The online count on the admin dashboard counts only visible people too, so don't use it to decide whether nobody is connected.
- **Forum posts from older data.** (#440) Fixed an issue where, with data left by an earlier version, opening certain forum posts could show content from outside that forum. Those posts now show as not found.
- **Built-in TURN server.** (#452, #462) If you turned on the built-in TURN server, it now has usage limits. One address (an IPv6 /64 counts as one) can hold up to 40 relays, and the server up to 500 in total; people who can connect directly don't use relays, and about 20 people behind one network who need a relay fit within one address's limit. One address can keep up to 64 TCP connections open, and the server up to 1,024. A TCP connection that doesn't set up a relay within 15 seconds, stays idle too long, can't be written to, or sends malformed data is closed. Turning the built-in TURN server off, changing its settings, or rebuilding it after a dynamic DNS address change now also closes its existing connections.
  - Make sure the server process's open-file limit (`nofile`) is at least 4096.
  - Calls relayed over TCP drop when the built-in TURN server is turned off, reconfigured or rebuilt, and people may need to rejoin the voice channel.
  - New log lines: `[turn] allocation quota reached`, `[turn] TCP connection limit reached; new connections are closed`, and a summary of closed TCP connections. Each is written at most once a minute.
- **Resetting a password.** (#452) If one address uses more than 10 invalid or expired reset links within a minute, the address is blocked: for 5 minutes the first time, permanently after that, until an admin removes it under **IP Bans**. A blocked address can't reach the server at all while blocked. Mistyping the new password doesn't count. Successful resets are limited to 5 per minute per address; after that you're only asked to wait. If your server is behind a reverse proxy, make sure `TRUSTED_PROXIES` is set, or everyone behind the proxy counts as one address.

## Signing in and accounts

- **Forgot password from a shared network.** (#435) Several people on the same network, such as a school or an office, can now ask for a password reset within the same minute without the address being blocked. After 3 requests from one address in a minute, the next one is asked to wait. Repeated requests for accounts or email addresses that don't exist still get the address blocked, as before.
- **Clearer messages on email link pages.** (#456) The reset-password, email verification and password-change confirmation pages now explain, in your language, when there have been too many requests, when your IP address is blocked, or when the server has a temporary error, and they tell you that the link hasn't been used yet. Before, they could show the server's raw message instead.
- **Switching accounts in one tab.** (#460) If you sign out and sign in with a different account in the same browser tab, you no longer briefly see the previous account's private groups, channels, direct messages, notifications or incoming calls. Switching accounts ends voice and calls in that tab.

## Your status

- **Status across devices.** (#451) If you're signed in on two devices, choosing **Do Not Disturb** or **Invisible** on one is no longer undone when the other goes idle, or when you come back to the other one. Known limitation: if you choose **Idle** by hand on one device, the other can still switch you back to **Online** when you use it.

## Connecting and reconnecting

- **Many people reconnecting at once.** (#453) When many people reconnect at the same time, for example after a server restart, connections are no longer dropped and restarted over and over. Known limitation: someone who leaves a voice channel during those few seconds can stay in the voice sidebar for about 5 seconds (up to about 35).
- **Changes made while you connect.** (#445) Changes other people make while your app is loading, such as nicknames, avatars, roles, joining or leaving voice channels, channel changes, badges and user groups, now show correctly once loading finishes. Before, the old value stayed until the next change. Known limitation: messages that arrive in those first second or two can leave an unread count one short or a direct message preview out of date, and screen sharing can briefly show the wrong state; this corrects itself with the next message or when you open the conversation.
- **Messages no longer disappear when you switch channels or reconnect.** (#461) Messages, edits, deletions, pins and reactions that arrive just as you switch channels or reconnect no longer disappear from the screen until you reload; the same applies to direct messages. If the channel you're in is deleted and you're moved to another one, new messages there show up right away. A direct message that's open while you reconnect keeps updating live.
- **No more endless loading.** (#448, #458) If the server can't prepare your data, the app no longer stays on the loading screen: it disconnects and tries again, waiting a bit longer each time. If no data arrives within about 45 seconds of connecting, the app reconnects on its own; if that keeps happening, it waits longer each time before reconnecting, up to 3 minutes. If the server's database is briefly unavailable, the app reconnects instead of showing a view with missing channels or unread counts.
- **Sending while reconnecting.** (#448) If you press send after reconnecting but before the app has finished loading, you see "Not connected — nothing was sent. Your message is still here." and your message stays in the input box.
- **Sign-out notices and permissions.** (#458) If your password is changed or your account is suspended while one of your devices is reconnecting, that device still gets the notice. If your permissions change while the app is loading, it reconnects to get the new permissions.

## Forums

- **Editing at the same time.** (#440, #444) If two people edit the same post, the one who saves second is stopped instead of silently overwriting the first: "This post was changed while you were editing. Your draft is still here — check the latest version before you save." Your draft stays, and the **Latest version** is shown below it. Saving now sends only the fields you changed, so other people's changes to other fields aren't overwritten. If you save without changing anything, the editor just closes. Changing only the title or tags no longer marks the text as edited.
  - For moderators: when only the title or tags of a post change, its existing text isn't checked against blocked words again.
- **Typing while saving.** (#447) While a post is saving or a new post is publishing, its fields can't be edited for a moment, so text typed during that time is no longer lost.
- **"Allow deleting" for forums.** (#447, #454) Forum channels now have an **Allow deleting** switch in their permissions panel. When it's off, authors no longer see a delete button on their own replies. People with the "Moderate messages" permission can still delete any reply, and forum admins can still delete other people's replies. The switch doesn't cover the post itself: when an author deletes a whole post, all of its replies, including other people's, are deleted with it.
- **Reply counts update live.** (#436, #443) When someone adds a reply with the reply box or deletes one, the reply count updates on everyone's screen right away.
- **Temporary server errors.** (#444, #449) When the server has a temporary error, a forum post shows "Failed to load" and tries again on its own, including the first time you open it, instead of saying the post doesn't exist. A post that takes more than 15 seconds to load is retried, and a post that's open reloads after you reconnect. Pinning, locking, archiving, editing and deleting show a general error in these cases instead of "not found". If the server briefly can't check your access to a channel, you're subscribed to its updates again automatically, without reconnecting.

## Channel notes

- **Editing at the same time.** (#457) If two people edit the same note, the one who saves second no longer silently overwrites the first. They see a conflict message, and their draft stays in the editor. The editor can't be changed while a save is in progress, and you can't save while a pasted image is still uploading. If the save gets no response, you're reminded to copy your draft first.
- **Loading errors.** (#454, #457, #460) If a note can't be loaded, you no longer get an empty note you could edit and save over the real one. Instead you see a message with a **Retry** button, and the last version that loaded, if any, stays on screen. If the list of people who can edit a note can't be loaded, the settings show an error and a retry instead of an empty list. Notes and channel groups show a general error during temporary server errors instead of saying they don't exist. Open notes refresh after you reconnect.

## Messages

- **Stickers, fonts and mentions while uploading.** (#454, #456) While attachments are uploading, the sticker button is disabled, and the font panel and the @mention list close. Before, a sticker added during an upload disappeared, and the font panel or mention list could change the text being sent.

## Server settings

- **Reordering and renaming channel groups.** (#456) If moving a channel or sub-group, renaming a group, or making a group private fails, you now see a message and the actual state is loaded again. Before, nothing was shown, and the order could end up only partly changed.
- **WebSocket monitor.** (#458) In the admin panel's WebSocket monitor, frames larger than 4 KB keep only their beginning and are marked as truncated. This saves a lot of memory on large servers when many people reconnect.

## Voice

- **Built-in TURN after a network error at startup.** (#437) If the server couldn't read its network interfaces when it started, the built-in TURN server no longer stays unable to relay until the server is restarted.

## For developers and integrations

- Forum posts in API responses and events now include `revision`. `PATCH /api/forum/posts/:id` accepts an optional `expected_revision` and returns `409` if the post changed since then. (#440)
- `PUT /api/channels/:id/note` now returns `409` for an existing note when `version` is `0` or missing. Before, it overwrote the note. (#457)
- `PATCH /api/users/me` accepts an optional `if_status`, so a status change only applies if the current status matches. Requests without it work as before. (#451)
- New WebSocket event `FORUM_POST_REPLY_COUNT` with the new reply count of a forum post. (#436)
- Some error codes changed where a server error used to be reported as something else (#456):
  - The reset-password, email verification and password-change confirmation endpoints return `500` instead of `400` on a database error.
  - `GET /api/channel-groups` returns `500` instead of `200` with an empty list when the query fails.
  - `PATCH /api/channel-groups/:id` returns `500` instead of `200` if the group can't be read back after saving, and `404` instead of `500` if the group was deleted at the same time.
  - Creating or updating a channel group returns `500` instead of `400` when the parent group can't be checked because of a database error.

## Notes

- Update the server to get these changes. The desktop app, the HakoCap screen capture engine and the game HUD are the same as in B2.6.69 apart from the version number.
- After the server is updated, reload web pages and desktop app windows that were already open so they get the new web client. If you had a channel note open for editing, copy your draft before reloading.
- The first start after the update adds a column to the database for forum post revisions; there is nothing to do by hand.
- If you go back to an earlier version, the Invisible and older-forum-data issues fixed above come back, and forum edits made while on that version aren't protected against being overwritten.
- After restoring a database backup, ask everyone to reload the pages they have open, so open channel notes show the restored version.
- Docker image: `ghcr.io/hakospace/hako:B2.6.70-pre`, also tagged `:pre`.
