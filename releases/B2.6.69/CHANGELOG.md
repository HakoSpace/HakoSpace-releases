# HakoSpace B2.6.69

Release date: 2026-11-29 (UTC)

This pre-release builds on B2.6.68; B2.6.62 is still the stable release. **Do Not Disturb** and **Invisible** now stay set when the server restarts, forum posts always show their latest text, and images come back on their own after a short `/uploads` limit. It also has security fixes for the server, an editorial update to the Privacy Policy, and, in the Windows desktop app, screen sharing with hardware screen encoding (HakoCap) that lowers its bitrate when your upload can't keep up. Most changes come with the server update; the HakoCap and game HUD changes need the desktop app update.

## Security fixes

This version fixes several security issues in the server. We recommend updating. What changes for server admins:

- **Uploaded files.** (#418) New uploads get longer random file names. Existing files keep their names, and their links keep working. If one source (an IPv4 address or an IPv6 /64) requests 120 files under `/uploads` that don't exist within a minute, all of its `/uploads` requests get `429` until that minute ends; the address is not blocked. Responses from `/uploads` are now `Cache-Control: private`, so a CDN no longer caches them.
  - **If your server is behind a CDN** (including a Cloudflare proxy or tunnel): after updating, purge the CDN cache for `/uploads/*` once, and don't use a CDN rule that overrides the server's `Cache-Control` for `/uploads`. Expect more traffic to reach the server, since the CDN no longer serves these files.
- **Built-in TURN server.** (#419) If you turned on the built-in TURN server, it now relays only to the UDP ports this server's voice connections use, and refuses everything else. This works on Linux, macOS and Windows. On other platforms (FreeBSD, OpenBSD and others) the built-in TURN server no longer relays; use an external TURN server with `TURN_URL` instead.
- **WebSocket library.** (#417) Updated to a version that fixes GO-2026-6278. The only visible difference is that an invalid WebSocket handshake now gets `426` instead of `400`.

## Signing up and signing in

- **Sign-ups from a shared network.** (#416) Several people on the same network, such as a school or an office, can now sign up within the same minute. After 2 successful sign-ups from one address in a minute, the next one is asked to wait (`429`) instead of the whole address being blocked. Repeated failed sign-ups and failed sign-ins still get the address blocked, as before. Successful sign-ins are limited to 60 per minute per address, also without blocking.
- **`Retry-After`.** (#416) `429` responses for signing in, signing up and resetting a password now include a `Retry-After` header.
- **Addresses blocked before this update** by the old sign-up limit are not unblocked automatically. You can remove them under **IP Bans** in the admin panel.

## Your status

- **Do Not Disturb and Invisible stay set.** (#425) If you choose **Do Not Disturb** or **Invisible**, it now stays that way after the server restarts or is updated. Before, a restart set everyone back to **Online** (the known issue mentioned in B2.6.67). **Idle** is set automatically, so after a restart you start as **Online** again. People who aren't connected always appear offline to others, including in the direct message list.
- **Online counts.** (#425) **Online Users** on the admin dashboard, the online count this server shows on hakoHub, and the AI assistant's list of online members now count the people who are connected right now. Before, they counted everyone who had connected since the last restart, so the numbers will be lower than before.
- **Updating.** The first start after the update keeps the status of people who are on **Do Not Disturb** or **Invisible** at that time; there is nothing to do by hand. If you go back to an earlier version, it still runs, but a status chosen while on that version isn't carried over when you update again.

## Forums

- **Post text is always up to date.** (#426) A forum post now shows the text the server has after you reload the page, after someone else edits it, and after you reconnect. Before, it could show older text, or no text at all. While the post reloads, **Edit** and the pin, lock and archive buttons are disabled for a moment. If reloading keeps failing, the post and the reply you're typing stay on screen, "Failed to load" is shown, and it tries again every 30 seconds.
- **Edited messages after reconnecting.** (#426) In other channels too, messages that were edited while you were disconnected now show as edited after you reconnect.
- **Forum admins can delete replies.** (#420) A forum admin assigned in the forum's settings can now delete other people's replies in that forum.
- **Archived posts can't be edited.** (#420) Nobody can edit an archived post, moderators included; unarchive it first. If a post is archived while you're editing it, saving shows "Couldn't save your edit because this post is archived…" and closes the editor; that edit isn't kept. While the editor is open, the pin, lock and archive buttons in the post header are disabled.
- **Delete confirmation.** (#420) When a moderator deletes a post, the confirmation now reads "All replies will be deleted with it, and the content will be hidden." It no longer mentions the database.

## Images

- **Images come back after a short `/uploads` limit.** (#427) When `/uploads` is limited for your network for up to a minute (see "Uploaded files" above), images, attachments, backgrounds and link preview images now load again on their own once the limit ends, without reloading the page, and attachments are no longer marked as missing because of it. In browsers that don't report the status of image requests, this works as before.
- **Game HUD.** (#427) In the Windows desktop app's game HUD, avatars and images also load again on their own once the limit ends. An image that doesn't exist is now requested once per voice call instead of three times. This part needs the desktop app update.

## Screen sharing

- **HakoCap adjusts to your upload.** When you share with hardware screen encoding (HakoCap) in the Windows desktop app and your upload can't carry the share, the share now lowers its bitrate step by step and raises it again when the connection recovers. A share also starts at a lower bitrate and goes up after a few seconds if the connection keeps up. Before, the bitrate stayed fixed, so on a slow upload viewers could get only a few frames per second. On an upload that is too slow for the share, there can still be some stuttering. This comes with the desktop app update; the server doesn't need to change.

## Desktop app

- **Electron 45.4.1.** (#431) Upstream bug fixes.

## Privacy Policy

- **Privacy Policy 2026-11-26 (editorial update).** (#423) Section 8 now points to the separate HakoSpace Website Privacy Notice for visits to hakospace.com and downloads from dl.hakospace.com; the part about email is unchanged. Apart from the dates, nothing else in the policy changed. Because this is an editorial update, people who accepted the previous version aren't asked to accept again.

## Notes

- Update the server to get most of these changes. The desktop app update is needed for the HakoCap and game HUD changes and for Electron 45.4.1.
- After the server is updated, reload web pages that were already open so they get the new web client.
- Docker image: `ghcr.io/hakospace/hako:B2.6.69-pre`, also tagged `:pre`.
