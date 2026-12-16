# HakoSpace B2.6.74

Release date: 2026-12-15 (UTC)

This pre-release builds on B2.6.73-pre; the current stable release is still B2.6.70. Forum unread counts now stay after a reload or reconnect, you can see as soon as you open a forum whether you can post in it, and forum posts and replies from bots or the API mark the forum as unread. Mention notifications go only to people who can see the channel. When you come back to a conversation, what you were typing is still there, and a reply quote no longer follows you into another conversation. In the desktop app, the copy buttons in Page Host settings and copying in the terminal now work. Several permission checks now refuse instead of allowing when a channel's settings can't be read or are damaged, so we recommend updating the server.

## Forums

- **Unread counts.** (#516) Unread and @mention counts for forum channels now stay after you reload or reconnect, and forum posts made while you were offline count as unread when you sign in. Viewing the **All** post list marks the forum as read; the **Pinned**, **Mine** and **Archived** filters don't. Deleted forum messages no longer count as unread. The first time the updated server starts, everyone's forum unread counts start from zero.
- **Knowing whether you can post.** (#526) If you can't post in a forum, **New Post** is disabled as soon as you open the forum, and the reason is shown under the header, for example "You don't have permission to post in this forum." The reply box inside a post is disabled the same way, and what you typed is kept. Before, you found out only after writing and sending. If a refusal still happens, the app explains it in your language.
- **Editing replies in locked or archived posts.** (#517) When a post is locked, only forum admins see **Edit** on its replies; when it's archived, nobody does. It comes back when the post is unlocked or unarchived. Before, **Edit** was offered and the change was refused when you saved it.
- **Posts and replies from bots and the API.** (#512) Forum posts and replies created by bots or through the API now mark the forum as unread for members who can see it but don't have it open, the same as posts made in the app.
- **Damaged forum settings.** (#521, #525) For admins: if a forum's **Who can post** setting is damaged, the forum settings open that section and show "This forum's posting permission setting is corrupted, so only forum admins can post right now. Choose a mode below and save to set it again." Before, it was shown as if every member could post. If the forum admin list is damaged, the settings show a notice and a **Clear and repair** button; while it's damaged, nobody on that list can act as a forum admin, and people with the **Moderate messages** permission still can. Saving other forum settings no longer overwrites either damaged value. When saving the forum settings fails, the message now explains what happened in your language.

## Messages

- **Reply quote when you switch conversations.** (#511) If you press **Reply** and then switch to another channel, direct message or forum post, the reply quote goes away and what you typed stays. Before, the reply still pointed at the old conversation and sending could fail with "(failed to send)".
- **Drafts when you come back.** (#523) What you were typing, the reply quote and the mentions you picked are still there when you come back to the same conversation: after switching between the channel and member tabs on a phone, going back from a forum post and opening it again, collapsing and expanding the chat next to a voice channel, or switching between channels and direct messages. Drafts are kept only in that browser tab and are cleared when it's closed. Attachments aren't kept, and on a phone the text doesn't follow you to another channel.
- **Switching while attachments upload.** (#514) If you send a message with attachments and switch to another channel or direct message while they upload, the message still goes where you sent it, and the reply, restored draft and mentions in the conversation you switched to are kept. Before, finishing the send cleared them.
- **Send button.** (#515) The send button has a new icon.

## Mentions and notifications

- **Who gets mention notifications.** (#522) A mention notifies only people who can see the channel. Only mentions whose @name is still in the message are sent: if you pick a mention and then delete the name, or pick one and switch to another conversation, that person isn't notified. This applies to channels and direct messages.
- **What the notification list shows.** (#527) The notification list, its unread count and push notification counts include only mentions in channels you can currently see. If you're removed from a channel, it's hidden from you or it's deleted, its mentions leave the list, and they come back if you can see the channel again. This also applies to notifications from before this update. The bell now shows the unread count from the server.

## Channel permissions

- **Sending turned off.** (#513) When sending is turned off for a forum channel (`send_enabled`, set through the API; the forum channel settings don't show this switch), replies posted through the API are refused too. People with the **Moderate messages** permission can still reply; forum admins can't. If the server can't read a channel's settings, for example during a temporary database error, sending and editing messages and AI bot replies are refused instead of allowed.
- **Damaged note channel settings.** (#520) If a note channel's settings are damaged, members can still read the note but can't edit it, while people who can manage the channel and the channel's creator can. Before, everyone could edit. Setting the edit permission again fixes it.

## Badges

- **Icon upload fails while creating a badge.** (#528) If the icon can't be uploaded when you create a badge, the badge is still created and the form closes, and a notice at the top names the badge, with an **Edit this badge** button that opens its edit form so you can upload the icon again. Before, pressing **Create** again made a second badge. The notice goes away once the badge has an icon or is deleted, or when you close it. A failed icon upload in the edit form now shows a message, and the upload can't be started twice.

## Desktop app

- **Copy buttons.** (#518) In the desktop app, **Copy spec for LLM** and copying the external link in **Server Settings** → **Page Host**, and Ctrl+C to copy a selection in the terminal, now work. Before, they did nothing, and with an `http` server on your local network **Copy spec for LLM** was greyed out. **Copied!** now appears only when copying succeeded. This is a web client change, so updating the server is enough.
- **Electron 45.6.2.** (#515, #507) The desktop app now uses Electron 45.6.2 (was 45.5.0).

## For developers and integrations

- `GET /api/channels/:id/forum/posts` and `GET /api/forum/posts/:id` include `can_post` and `post_blocked_reason` (`who_can_post_denied` or `who_can_post_unreadable`). When a forum's posting setting is damaged, `POST /api/channels/:id/forum/posts`, `POST /api/forum/posts/:id/reply` and forum replies over WebSocket answer `403` `FORBIDDEN` with `details.reason` `who_can_post_unreadable` (was `500`). If the check itself fails, the answer is `500` `INTERNAL_ERROR` with `details.reason` `post_permission_check_failed`. (#526)
- `POST /api/forum/posts/:id/reply` answers `403` `FORBIDDEN` with `details.reason` `send_disabled` when the channel's `send_enabled` is off, unless the sender has the Moderate messages permission. Sending a reply again with the same `client_msg_id` after it succeeded still returns the original reply. (#513)
- Forum posts and replies created with `POST /api/channels/:id/forum/posts` and `POST /api/forum/posts/:id/reply` now send `CHAN_ACTIVITY` to members who can see the forum. Its `mentions` is `null`, because these endpoints don't take mentions. (#512)
- `PATCH /api/channels/:id/forum/settings` checks the IDs in `forum_admins` and answers `400` `INVALID` with `details.reason` `forum_admins_id_invalid` for an invalid one. A stored `forum_admins` value that doesn't parse strictly is treated as no forum admins. (#525)
- `GET /api/notifications` (including `unread_count`) and the notification read and delete endpoints only cover mentions in channels you can currently see; acting on one you can't see answers `404`. (#527)
- READY's `read_states` and `GET /api/reads` include only channels you can see and your own direct messages. (#516)
- For a note channel with damaged settings, `GET /api/channels/:id/note` returns `can_edit: false` for regular members, and saving or locking the note answers `403`. (#520)
- The protocol version is unchanged.

## Known issues

- Mentions in forum posts and replies created by bots or through the API don't notify anyone, because those endpoints don't take mentions yet.
- The notification list loads only the latest 50 notifications. If those are all read and older ones aren't, the bell shows unread notifications while the **Unread** tab is empty; **Mark all read** clears them. (#527)
- In a forum's **All** list, new replies to posts that aren't on screen, for example beyond the first page, also count as read. While you have a post open, new replies to other posts in the same forum show as unread only after you reload. (#516)
- If a forum's posting settings change, or you're given the **Moderate messages** permission, while you have the forum open, open the forum again to update whether you can post. (#526)
- In the desktop app, if you hold the mouse button down on a copy button for more than 5 seconds before releasing it, nothing is copied and no message is shown; click it again. (#518)
- If the message you're replying to is deleted while you're disconnected, the reply quote may still be there after you reconnect, and sending is refused. Cancel the reply or reload the page, then send again. (#505)
- In the game HUD panel, if the images around the messages you're viewing add up to more than 128 MB, for example a dozen large GIFs without previews, the extra ones show as too large, and some of them may be downloaded again as you scroll. (#506)
- In the desktop app, if you stop a game HUD share within about a second of pressing Share, the screen picker can open over the game and stay there until you close it or choose something. (#491)

## Notes

- Update both the server and the desktop app. Almost all changes are in the server and the web client, which the server provides to browsers and the desktop app; the desktop app update brings Electron 45.6.2. The game HUD and the HakoCap screen capture engine are the same as in B2.6.73-pre.
- After the server is updated, reload web pages and desktop app windows that were already open so they get the new web client.
- There are no database schema changes, but the first start of the updated server runs a one-time update of forum read positions: it adds or moves forward one entry per member and forum, and on a large server that start takes a little longer. The server log shows a line beginning with `[forum] read cursor migration:`.
- A forum admin list stored in an unexpected form, which earlier versions accepted, is treated as damaged after the update, and the people on it are no longer forum admins. The forum settings show a notice; assign the forum admins again.
- If you build the server from source, use Go 1.27.5 or later.
- Docker image: `ghcr.io/hakospace/hako:B2.6.74-pre`, also tagged `:pre`.
