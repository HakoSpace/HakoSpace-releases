# HakoSpace B2.6.71

Release date: 2026-12-08 (UTC)

This pre-release builds on B2.6.70, which is also the current stable release. A browser can now be signed in to one account at a time, and the lists and drafts it keeps are separate for each account. Direct message calls end on their own when one side drops, the list of people sharing their screen stays correct after a reconnect, and saving built-in TURN settings no longer leaves TURN stopped. Rounded corners use a smoother curve, and the Light theme is easier to read. This version also has security fixes in the server and web client, so we recommend updating.

## Security fixes

This version fixes several security issues. We recommend updating. What changes:

- **One account per browser.** (#472) A browser can now be signed in to one account at a time. Before, a tab left open on one account could act as an account signed in later in another tab, for example publishing a forum post under the wrong name. What you'll notice is under "Signing in and accounts" below.
- **Lists and drafts kept in the browser.** (#466, #470) Favorite users, pinned direct messages and unsent forum post drafts are now kept separately for each account, so someone who signs in after you on the same browser no longer sees yours.
- **Direct message calls.** (#474, #483) People who aren't in a direct message call can no longer end it or find out whether it's happening.
- **Built-in TURN server.** (#467) Fixed an issue where turning the built-in TURN server off and on, or rebuilding it after a dynamic DNS address change, could occasionally stop the whole server. If you use the built-in TURN server:
  - It now offers IPv4 UDP relays only. Clients that explicitly ask for an IPv6 or TCP relay are refused; browsers don't normally ask for these, so calls aren't affected.
  - STUN requests with attributes it doesn't support are answered with error 420, which some NAT testing tools show.
  - Its warning and error log lines are limited to 10 a minute for each kind; the rest are summarized in one line (`… left out in the last 1m0s …`).
  - Relays were checked with Chromium-based browsers. If people call through the built-in TURN server from Firefox or Safari, check a call once after updating.

## Signing in and accounts

- **Switching accounts in another tab.** (#472, #481) When another tab signs in to a different account, this tab reloads as that account and tells you: "You switched accounts in another tab, so this tab was reloaded as the current account." When another tab signs out, this tab goes to the sign-in page with "You signed out in another tab." Text you hadn't sent yet in a channel or direct message, including the people you @mentioned, is kept and comes back when you return to that conversation on the same account. Attachments can't be kept, and the notice asks you to add them again. To use two accounts at once, use two different browsers or a private window.
- **Signing out and the sign-in pages.** (#472) Signing out now reloads the page. While you're signed in, opening the sign-in, registration or forgot-password page takes you back to the app; sign out first to switch accounts. Password reset links still work. If a tab ever keeps reloading, it stops on "This tab needs a reload"; press **Reload this tab** once.
- **Email link pages.** (#481) The email verification, reset-password and password-change confirmation pages no longer change when another tab signs in or out, so the link and a half-typed password stay. These pages use the default theme and don't show the server's own name or icon. Leaving one, for example with **Go to Login**, loads the app again.
- **Password changed on another device.** (#465) If your password is changed on another device while this one is reconnecting, this device now shows "Your password was changed and you have been logged out here." Before, it just went back to the sign-in page.
- **Switching accounts while joining voice.** (#466) If you switch accounts while a voice join is still waiting, for example for microphone permission, the join is cancelled, so the new account doesn't end up in that voice channel.
- **Favorites and pinned direct messages.** (#470) These lists are now kept for each account and are still there when the same person signs in again. With the same account open in two tabs, a change in one tab no longer undoes a change in the other.
- **Forum drafts.** (#466) Drafts of new forum posts are now kept for each account.

## Connecting and reconnecting

- **Back online after a network drop.** (#465) When the network drops and comes back, for example after switching Wi-Fi or waking from sleep, the app reconnects and resumes live updates on its own; before, it sometimes needed a reload. "Reconnected" now appears only once your data has finished loading, and messages you read just before reconnecting no longer show as unread again.
- **No blank page at startup.** (#481) If the version check at startup gets stuck, the app now gives up after a few seconds and starts as usual.
- **Screen sharing after a reconnect.** (#482, #484) After a server restart or a reconnect, the list of people sharing their screen corrects itself: you no longer miss someone who is sharing, or see a share that has already stopped. During a direct message call, a short network drop no longer closes the other person's shared screen.

## Voice and calls

- **Dropped direct message calls end on their own.** (#474) If one side of a direct message call loses its connection, including when the built-in TURN server is rebuilt or turned off, the call ends within about 3 seconds and either of you can call again right away. Before, the call could stay busy.
- **Hanging up.** (#483) The hang-up button in the direct message header, and calling someone else while a call is still connecting, now cancel the pending join and release your microphone right away.
- **Voice timer.** (#486) The "Connected" timer in voice now counts from when you joined. Before, it counted from when the voice channel was opened, so joining a channel someone else had opened could start at about 00:15.
- **TURN changes reach the app sooner.** (#474) The app now keeps its voice connection settings for at most 5 minutes (30 seconds when no TURN server is offered) instead of an hour, so changes to TURN settings take effect sooner.

## Appearance

- **Smoother rounded corners.** (#487) Rounded corners in the app, the desktop app and the game HUD now use a smoother, continuous curve; the corner sizes are the same. Circles and pill shapes, such as avatars, stay round. Browsers that don't support this, such as Safari and Firefox, look the same as before.
- **Light theme.** (#471, #486) Text in the built-in Light theme is easier to read: channel names, headings, author and member names, **Pinned**, direct message previews, the user panel, settings headings, the account card and the unread dot. Media controls are light on every theme. If an admin had changed the built-in Light theme, it's left as it is.
- **Emphasis Text color.** (#471, #486) The custom theme editor has a new **Emphasis Text** color in the Text group, used for headings and the unread dot among others. Custom themes copied from the old Light theme should set it, or be copied again from the new Light theme.
- **Badges next to names.** (#471, #486) In the member list and the voice participant list, badges no longer squeeze the name. Badges that don't fit are folded into a **+N** button at the end of the row, which shows them all when you press it with a mouse, keyboard or touch; hovering the name lists the folded ones. For custom badge colors, the text switches to black or white when it would be hard to read. Colors that aren't plain opaque colors, which can only be set through the API, show the default colors.
- **Theme cards.** (#471) The **Clone** button on theme cards no longer covers the theme's name, and clicking a card no longer creates an unwanted "(copy)" theme.

## Messages

- **Direct message previews.** (#471) The direct message list now shows "[Sticker]" and text such as "Call declined" instead of raw markup.

## Server settings

- **Saving built-in TURN settings.** (#474) Saving a TURN setting without changing it no longer restarts TURN. If a new port or address can't be used, for example because another program is using the port, you see "Couldn't apply this TURN setting, so it wasn't saved and TURN keeps its previous settings." The setting stays at its previous value and TURN keeps running; before, the save succeeded and TURN stopped. The port must be a number from 1 to 65535. Saving a hostname that needs a DNS lookup can take up to 10 seconds. If TURN is running but its TCP listener couldn't start, the panel says so; press **Save** on the port again, even without changing it, to retry.
- **TURN port in the panel.** (#483) The panel shows the port the server is actually using. If the port stored in the database isn't valid, the panel says the server is using 3478 for now and that saving writes the port shown; the database isn't changed until then, and the server logs a warning at startup. When an external relay (`TURN_URL`) is in use, the panel explains that the port is for the built-in TURN server.
- **Backups and TURN.** (#483) A backup now waits for a TURN setting that's being applied, so it never contains a value that wasn't confirmed.
- **Audit log.** (#471) Entries about IP bans, invite codes and test email recipients now show the full value instead of a shortened one.
- **Forum settings.** (#471) Changing a forum channel's settings for the first time no longer sometimes fails.

## For developers and integrations

- `POST /api/auth/refresh` accepts an optional `access_token`. When the refresh token is rejected and that access token was issued before the account's last password change, the response is `401` with error code `SESSION_REVOKED`; other responses are unchanged. (#465)
- `PUT /api/settings` returns `400` (`BAD_REQUEST`) for an invalid `turn_port`, and `409` (`TURN_APPLY_FAILED`) when a new `turn_port`, `turn_public_ip` or `turn_hostname` can't be applied; the value isn't saved. When the port is confirmed, the response includes `port_epoch` and `port_rev`. (#474, #483)
- `GET /api/admin/turn/status` and `POST /api/admin/turn/toggle` now include `tcp_enabled`, `port`, `port_invalid`, `port_epoch` and `port_rev`. (#474, #483)
- `GET /api/ice-config` includes `ttl_seconds`. (#474)
- REST message lists for channels and direct messages include `is_pinned`, `pinned_by` and `pinned_at`. (#471)
- Theme colors accept a new `emphasis` key. (#471)
- WebSocket: `CALL_END` and `CALL_DECLINE` from someone who isn't in the call are ignored, and the server sends `CALL_END` (`reason: "ended"`) when a connected call's media drops. `UPGRADE_TO_VIDEO`, `CALL_ANSWER` and `CALL_OFFER` answer people who aren't in the call with `NOT_FOUND` (it was `FORBIDDEN`). (#474, #483)
- WebSocket: `SCREEN_STATE` frames carry a per-channel `mark`, and the new `SCREEN_SNAPSHOT_REQ` op is answered by `SCREEN_SNAPSHOT` with the current screen sharers of the rooms you can see. The protocol version is unchanged. (#482)

## Notes

- Update the server to get most of these changes. Also update the desktop app: it moves to Electron 45.5.0 (Chromium 156.0.8078.109), its own windows get the new corners, and it includes a rebuilt game HUD. The HakoCap screen capture engine is the same as in B2.6.70.
- After the server is updated, reload web pages and desktop app windows that were already open so they get the new web client. Tabs still on the old web client keep the old behavior, and favorite users or pinned direct messages added in them are lost the next time they load.
- The first time the new version loads in a browser, drafts of new forum posts saved before the update are removed, and the existing favorite users and pinned direct messages go to the account signed in at that moment, or are cleared if no one is signed in.
- The first start after the update moves the built-in Light theme to the new colors, unless an admin has changed it; there's nothing to do by hand.
- If you go back to an earlier version, restore the backup you made before updating; not everything is guaranteed to work after going back without it. For example, an earlier web client doesn't show favorite users and pinned direct messages; they come back when you update again, but changes made in between are lost.
- Docker image: `ghcr.io/hakospace/hako:B2.6.71-pre`, also tagged `:pre`. Its base images (`node:22-slim`, `debian:bookworm-slim`) are updated.
