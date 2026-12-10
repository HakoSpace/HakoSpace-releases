# HakoSpace B2.6.72

Release date: 2026-12-10 (UTC)

This pre-release builds on B2.6.71-pre; the current stable release is still B2.6.70. Badge text uses the color chosen for it again, and badges can now have a text outline. More of the built-in Light theme is easy to read. Deleting a forum reply that others have answered leaves a placeholder, so their replies stay visible. The desktop app follows the system language on first launch and opens email and phone links after asking you. The game HUD no longer offers browser menus or shortcuts, and the Docker image is smaller.

## Appearance

- **Badge text colors.** (#493) Badge text is drawn in the color chosen for it again. Since B2.6.71-pre, light badges such as Owner were shown with black text, and changing their text color had no effect. Role tags in the member list also use the saved text color. The system Owner badge is back to white text on gold; to make it easier to read, turn on the outline or change its colors.
- **Badge text outline.** (#493) Badge settings have a new **Text Outline** option and **Outline Color**, for when the text and background colors are too close. The outline applies to the name and emoji of badges with a background, not to image icons. The settings show the text's contrast ("Text-to-background contrast", "Text-to-outline contrast") and warn "Under 4.5:1, may be hard to read" below 4.5:1, but still let you save. When creating a badge, turning off **Show background** or **Show name** is now saved as you set it; before, both were saved as on.
- **Light theme.** (#489, #495) In the built-in Light theme, text in settings and the dashboard, input boxes, statistics, the version string and avatar letters are now readable; before, some of it was white on a light background. Green (success), blue (links) and red (danger) are darker, so text and buttons in these colors are easier to read. Icons on solid green and red, such as the sidebar microphone when muted or speaking, the call bar, incoming calls and the end-call button, are white.
- **Button text in custom themes.** (#489) Text on solid accent, success and danger buttons now uses the theme's **On Accent**, **On Success** and **On Danger** colors, so changing them in a custom theme takes effect; before, it was always white.
- **Controls on media.** (#495) The delete button on stickers and the mute button on shared screens are red with white text in every theme. The delete action on theme cards is easier to read, and the overlay shown when you point at a banner to change it is darker.

## Forums

- **Deleted replies that have replies.** (#498) Deleting a reply that others have replied to leaves "This reply was deleted" in its place, without the author, content, attachments or reactions. The replies under it still show and can be replied to, and their quote line says "Original message was deleted"; before, they disappeared along with it. When the replies under it are deleted too, the placeholder goes away. A reply with no replies under it disappears as before.
- **Who can post.** (#494) If a forum's "who can post" setting can't be read, only forum moderators, people who can manage messages and the owner can post or reply there; before, everyone could. Forum settings with an empty or invalid member entry are refused, so a setting that would stop the forum from accepting posts can't be saved.
- **Attachments.** (#494) Forum posts and replies created through the API follow the server's attachment limits, the same as chat messages.

## Signing in

- **Addresses with a trailing slash.** (#492) The reset-password, email verification, password-change confirmation and sign-in pages no longer load blank when the address ends with an extra slash, for example `/reset-password/#token=…` typed by hand or changed by an email program.

## Desktop app

- **Language on first launch.** (#497) The first time the desktop app starts, before it has a language setting, it follows the system language: Traditional Chinese systems get Chinese, and all others, including Simplified Chinese, get English. Before, the startup screen, update notices and tray menu were in English while the welcome screen that followed was in Chinese.
- **Email and phone links.** (#497) `mailto:` and `tel:` links in the app and in notes now open after you confirm. The desktop app asks "Write an email to the following address with your default mail app?" or "Call this number with your default phone app?", shows the address or number, and hands it to your default app only when you press **Open**; **Cancel** is the default. Only the recipient is passed on; a subject, body or copy recipients aren't filled in. Background tabs and minimized or hidden windows don't ask, and only one confirmation shows at a time. Other kinds of links, such as `file:` and `smb:`, still don't open, and `mailto:` and `tel:` links inside IO apps, Pages and the terminal window still don't open either.
- **Sharing after a game HUD share that didn't start.** (#491) If you press Share in the game HUD and that share doesn't actually start (you cancel, stop it while it's getting ready, another share replaces it, or it times out), sharing your screen from the app shows the picker as usual. Before, for up to 90 seconds it could start sharing that game window without asking. The next, unrelated game HUD share is also no longer refused once.

## Game HUD

- **Privacy.** The game HUD panel no longer opens the browser's right-click menu, and browser shortcuts, such as the one for the download list, are turned off in it. Links in messages are no longer treated as links by the panel, so pointing at or pressing them doesn't contact the linked site; they still look like links, and clicking them does nothing, as before. With an outdated WebView2 Runtime, a few browser shortcuts may still work; Windows normally keeps it up to date.

## For developers and integrations

- `POST /api/badges` and `PATCH /api/badges/:id` accept `text_outline` (`0` or `1`) and `outline_color` (`#rrggbb`); other values return `400`. (#493)
- `POST /api/channels/:id/forum/posts` and `POST /api/forum/posts/:id/reply` check attachments the same way as sending a message over WebSocket and return the same errors: `403` `UPLOADS_DISABLED`, `413` `FILE_TOO_LARGE` and `409` `CHANNEL_STORAGE_FULL`. `PATCH /api/channels/:id/forum/settings` returns `400` `INVALID` (`who_can_post_id_invalid`) for an empty or invalid member id. (#494)
- `GET /api/forum/posts/:id/thread`, `GET /api/channels/:id/messages` and `MSG_SYNC` can include placeholder rows for deleted replies that still have replies under them; these carry only `id`, `reply_to_id`, `created_at` and `deleted_at`. `MSG_DELETED` for such a reply carries an optional `placeholder: true`; clients that don't know it remove the row as before. The protocol version is unchanged. (#498)
- `GET` and `HEAD` requests for `/login`, `/register`, `/verify-email`, `/verify-password-change`, `/forgot-password`, `/reset-password` and `/terminal` with a trailing slash are redirected with `308` to the address without it; the query string is kept. Other paths are unchanged. (#492)

## Known issues

- In the desktop app, if you stop a game HUD share within about a second of pressing Share, the screen picker can open over the game and stay there until you close it or choose something. (#491)

## Notes

- Update both the server and the desktop app. The server carries the badge, Light theme, forum and sign-in page changes, and phone links in notes. The desktop app carries the language, the email and phone link confirmation and the game HUD share fix, and includes the rebuilt game HUD. With an updated desktop app on a server that isn't updated yet, sharing from the app may still skip the picker for up to 90 seconds after a game HUD share that didn't start. Electron (45.5.0) and the HakoCap screen capture engine are the same as in B2.6.71-pre.
- After the server is updated, reload web pages and desktop app windows that were already open so they get the new web client and the new Light theme colors.
- The first start after the update moves the built-in Light theme to the new colors, unless an admin has changed it, in which case it's left as it is. Going back to an earlier version doesn't change the colors back.
- Badges get two new settings in the database, added automatically at startup; existing badges have no outline. A badge whose text color is the same as its background color, such as white on white, now shows text that can't be seen; an admin needs to change its colors. An earlier version ignores the new settings, and badges show without an outline.
- If a forum's "who can post" setting was damaged in the database, which only happens through manual database edits, regular members can't post there after the update until an admin saves the forum settings again. Saving sets it to all members, so set the list again if the forum used one.
- If your reverse proxy adds a trailing slash to the page addresses listed under "For developers and integrations", it will loop with the new redirect; change that proxy rule. Serving HakoSpace under a sub-path, such as `/hako/`, isn't supported.
- Docker image: `ghcr.io/hakospace/hako:B2.6.72-pre`, also tagged `:pre`. It now stores the server binary once instead of twice, so it's about 20 MB smaller to download; what it runs, its user (uid 10001) and the ownership of `/app` and `/app/data` are unchanged. (#490)
