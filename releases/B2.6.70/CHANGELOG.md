# HakoSpace B2.6.70

Release date: 2026-12-05 (UTC)

The first stable release since B2.6.62, covering eight pre-release cycles. Most
of it is security work: password reset and email links, sign-in and sign-up
limits, permission checks, IO app rooms, forum posts, uploaded files, the
built-in TURN server and the Invisible status. Server updates are now checked
against a release signature, a new server asks for a one-time setup code before
its owner account can be created, and the password rules change. The desktop app
moves to Electron 45 with stricter certificate and permission handling, and
hardware-encoded screen sharing (HakoCap) copes better with a poor upload.
Forum posts and channel notes no longer silently overwrite someone else's edits,
**Do Not Disturb** and **Invisible** now survive a server restart, and the app
recovers more reliably when many people reconnect at once.

We recommend updating every server and desktop app. Read "Before you update"
first.

## Before you update

### Updating from B2.6.62

- **Signed releases.** Every release now ships `SHA256SUMS.txt.minisig`, a [minisign](https://jedisct1.github.io/minisign/) signature of `SHA256SUMS.txt`. From this version on, the server downloads an update only if that signature verifies against the release key built into the server and names the version being installed; otherwise nothing is downloaded or installed. It also refuses to install an older pre-release, or a release from an older version line (such as 2.5); an older stable 2.6 release is still accepted, so a server can switch from the pre-release channel to the stable one. An update that an older version downloaded but did not install is discarded when this version starts.
  - The update from B2.6.62 to this version is still carried out by B2.6.62, which does not check signatures. To check the download by hand: `minisign -Vm SHA256SUMS.txt -P RWRPLLtYTs8GOJCe29x96BK7SSlIvh1fmUx37XbkY79H6XEFfUa80IAB` must print `Trusted comment: hakospace tag=B2.6.70`; otherwise do not use the files. Then compare the file's hash with the matching line in `SHA256SUMS.txt` (for example `sha256sum -c --ignore-missing SHA256SUMS.txt`).
  - Docker images are not covered by this signature; with Docker you keep updating by pulling the new image.
- **Database.** The first start adds an index to the messages table (this takes a moment on a server with many messages), two columns to the table of email and password links, a column for each member's chosen status, and a column for forum post revisions. There is nothing to do by hand. We recommend backing up the server's data folder before updating.
- **Going back to B2.6.62** brings back the security issues fixed in this release. A status chosen while on the older version isn't carried over when you update again, and forum edits made while on it aren't protected against being overwritten.
- **Reload open pages.** After the server is updated, reload web pages and desktop app windows that were already open so they get the new web client. If you had a channel note open for editing, copy your draft before reloading.

### Accounts, passwords and email

- **New servers need a setup code to create the owner account.** When a server that has no owner yet starts, it writes a one-time setup code to its log, and the registration page asks for it before the first account (the owner) can be created. With Docker, find it with `docker logs <container name>`. With the server binary, it is in `<DATA_DIR>/hako.log` (by default `data/hako.log`) and in the terminal output; when the output is redirected into a file, it is written only to `hako.log`. The code stops working once the owner exists; until then, every restart writes a new one. Copy it carefully: a wrong code counts as a failed registration, and a few failed registrations from one address within a minute block that address (for 5 minutes the first time, permanently if it happens again). On a server without an owner, nobody can remove such a block from the admin panel. Servers that already have an owner are not affected.
- **New password rules.** Passwords now need at least 8 and at most 128 characters, in any combination (letters and numbers are no longer required), and the most commonly used passwords are refused. This applies when registering, changing a password and resetting one. Passwords that are already set keep working, and nobody has to change theirs.
- **Email Verification without an email service.** When registration is set to Email Verification but the server has no email service set up, registering is now refused with a message saying so, and no account is created. Before, an account was created and verification links could be read from the server log; the log no longer contains them. Set up Email Proxy, or choose another registration mode. Accounts that registered this way and are still waiting for verification cannot sign in until they verify, so they need an email service.
- **Changing or removing your email address** now needs your current password. On a server with no email service set up, changing your own address is refused and it stays as it was; removing it still works.
- **Email settings: some fields now need the "Administrator" permission.** The fields that decide how and where the server's emails are sent (the provider, SMTP host, port, user and password, the sender address, and the Base URL) can now be changed only by members with "Administrator". Members with only "Manage security" can still change the sender name and send test emails.
- **Email links.** Password reset, email verification and password-change confirmation links now carry their code after `#`, so it is never sent to the server in the address. If your email provider has click tracking turned on and drops the part after `#` when redirecting, recipients see a message that the link code is missing; turn click tracking off for these emails.
  - Email verification links sent before updating no longer work; users can request a new one from the login or registration page. Password reset and password-change confirmation links sent before updating keep working until they expire.
  - Password reset emails now go only to a verified address. On an account whose email is not verified yet, **Forgot password?** says the account has no verified email; an admin can use the new **Generate password reset link** instead (see Features).
- **Sign-in, sign-up and password reset limits.** These limits now count an IPv6 /64 network as one address. For signing in, only failed attempts now count toward getting an address blocked; successful sign-ins are limited to 60 a minute per address without blocking. Several people on the same network can sign up or ask for a password reset within the same minute; after that they are asked to wait (`429` with `Retry-After`) instead of the address being blocked. Repeated failed sign-ups, failed sign-ins, and password reset requests for accounts or email addresses that don't exist still get the address blocked. New: if one address uses more than 10 invalid or expired password reset links within a minute, it is blocked for 5 minutes the first time and permanently after that, until an admin removes it; mistyping the new password doesn't count. A blocked address can't reach the server at all while blocked. Addresses blocked before this update by the old sign-up limit are not unblocked automatically; you can remove them under **IP Bans** in the admin panel.
- **Behind a reverse proxy,** make sure `TRUSTED_PROXIES` is set so the server sees the real client address. Otherwise everyone behind the proxy counts as one address, and a block (which stops every request from that address, not just sign-ins) shuts everyone out. The server now closes connections that sit idle for 180 seconds between requests, so if the proxy keeps idle upstream connections open longer, its first request on such a connection may fail (proxies normally retry it). If your proxy logs request bodies, note that link codes are now sent in POST bodies.

### Server behavior

- **The server log is private.** `hako.log` and its rotated copies in the data folder are now readable and writable only by the account that runs the server. If something else reads `hako.log` (a log collector, or another account on the host of a bind mount), it can no longer read it after updating; read the server's standard output or journal instead. With a custom `DATA_DIR`, the log is `<DATA_DIR>/hako.log`. On Windows, which has no file permission bits, the file keeps the folder's access rules.
- **Built-in TURN server.** If you turned on the built-in TURN server:
  - It now relays only to the UDP ports this server's voice connections use. This works on Linux, macOS and Windows; on other platforms (FreeBSD, OpenBSD and others) it no longer relays, so use an external TURN server with `TURN_URL` instead.
  - It now has usage limits: one address (an IPv6 /64 counts as one) can hold up to 40 relays and the server up to 500; one address can keep up to 64 TCP connections open and the server up to 1,024. People who can connect directly don't use relays, and about 20 people behind one network who need a relay fit within one address's limit. Make sure the server process's open-file limit (`nofile`) is at least 4096.
  - Turning it off, changing its settings, or rebuilding it after a dynamic DNS address change now closes its existing connections, so calls relayed over TCP drop and people may need to rejoin the voice channel.
  - New log lines: `[turn] allocation quota reached; new allocations are refused`, `[turn] TCP connection limit reached; new connections are closed`, and a summary of closed TCP connections. Each is written at most once a minute.
- **Uploaded files.** New uploads get longer random file names; existing files keep their names and links. If one source (an IPv4 address or an IPv6 /64) requests 120 files under `/uploads` that don't exist within a minute, its `/uploads` requests get `429` until that minute ends; the address is not blocked. Responses from `/uploads` are now `Cache-Control: private`. Images, attachments, backgrounds and link preview images, including avatars and images in the desktop app's game HUD, load again on their own once the limit ends, without reloading.
  - **If your server is behind a CDN** (including a Cloudflare proxy or tunnel): after updating, purge the CDN cache for `/uploads/*` once, and don't use a CDN rule that overrides the server's `Cache-Control` for `/uploads`. Expect more traffic to reach the server, since the CDN no longer serves these files.
- **Online counts.** **Online Users** on the admin dashboard, the online count this server shows on hakoHub, and the AI assistant's list of online members now count the people connected right now. Before, they counted everyone who had connected since the last restart, so the numbers will be lower. People on **Invisible** are not counted on the admin dashboard or the monument, so don't use the dashboard count to decide whether nobody is connected. The monument's online time, peak and peak time start again from zero after updating.
- **Built-in IO apps** (Snake.io and Whiteboard) are now updated with the server. At its first start on this version, the server compares them with the copies built into this version. An app that is identical, or is only missing files (such as the thumbnails added in B2.6.61), is completed if needed and from then on updates automatically. An app whose files differ is treated as changed and kept as it is; its card in Settings › IO Apps shows a notice when the built-in version is newer. To have such an app update automatically from now on, press **Reset to built-in** once; this discards any custom changes to that app.
- **Backups** made from the admin panel now always contain a consistent snapshot of the database as `hako.db` at the root of the zip, wherever `DB_PATH` points, and backup files can be read and written only by their owner. A backup contains the server's secrets, so store it securely. See Notes for how to restore one.
- **CSP violation log.** The server now replaces the query part with `?<redacted>` and drops the part after `#` in the addresses it writes to `csp-violations.log`. Files written before updating (including rotated copies, and backup zips that contain them) may still hold full link addresses; those links stop working within 24 hours at the latest, and you can delete these files after updating.
- **Automatic TLS certificates:** if getting the first certificate takes more than 30 seconds, the connection waiting for it fails; try again.
- The `JWT_EXPIRY_HOURS` setting, which never had any effect, was removed.

### Desktop app

- **Certificates.** An invalid certificate, such as a self-signed one, is now accepted only for the servers you have saved in the app, so your own self-hosted servers work as before. Everything else (update checks and downloads, GitHub, links that members post, websites in the in-app browser) gets the normal certificate checks. The app never sends a client certificate, so a server that requires one (mutual TLS) cannot be used from the desktop app.
- **Permissions.** Camera, microphone and screen access is given only to saved servers. Websites in the in-app browser are refused every permission except copying to the clipboard, so, for example, a video's full-screen button no longer works there. While the main window is hidden in the tray or minimized, server pages can no longer bring it back, open new windows or open the screen share picker. Links on a page open in your browser only if they are `http` or `https` links.
- **No spell checking on Windows and Linux.** The app no longer downloads spell-check dictionaries from Google when it starts, so misspelled words are no longer underlined there.

### Docker

- This release is tagged `:B2.6.70` and `:latest`, and `:pre` moves to it as well. The image is built on an updated Debian bookworm-slim base. If you build the image yourself, the build stage now uses `golang:1.27.4-bookworm`.

## Features

### Accounts and sign-in

- **Password reset links from an admin.** In Settings › Members, a **Generate password reset link** button (the key icon) appears on the rows of members you can generate a link for. A member with "Administrator" can generate a one-time link and hand it over through another channel; it works whether or not the server has an email service.
  - Admins can generate links for regular members, and the owner can also generate them for admins. Nobody can generate one for the owner, a bot or themselves, and only the owner can generate one for a member with terminal access.
  - A link is valid for 1 hour and works once. Generating another link, a password reset email, or a change to the member's email address makes earlier links stop working, and so does the admin changing their own password. When the link is used, the server checks again that the admin still has the authority to issue it.
  - The link is shown only once and is never written to the server log or the Audit Log. The Audit Log records who generated a link for whom, and when it is used or refused.

### Your status

- **Do Not Disturb and Invisible stay set** when the server restarts or is updated. **Idle** is set automatically, so after a restart you start as **Online** again.
- **Invisible means offline to others.** While you're on **Invisible**, other members always see you as offline: in the member list, the direct message list and the AI assistant's answers. You still see yourself as **Invisible** on all your devices, and people in the same voice channel still see you there. Things others see you do directly, such as typing in a direct message or calling someone, still show that you're active.
- **Your status follows the server.** The status in your personal control bar matches the one the server has for you: a change on another device shows up here too, and after signing in it shows your real status instead of always **Online**. Choosing **Do Not Disturb** or **Invisible** on one device is no longer undone when another device goes idle or becomes active.
- **Going idle automatically.** While your status is **Online**, it changes to **Idle** after 5 minutes without activity and back when you are active again. If you choose a status yourself, it is not changed automatically. Known limitation: if you choose **Idle** by hand on one device, using another device can still switch you back to **Online**.
- **Desktop app:** the status ring around each server icon in the multi-server sidebar shows the same status as that server's control bar, and no ring is shown after you sign out.

### Forums

- **Editing at the same time.** If two people edit the same post, the one who saves second is stopped instead of silently overwriting the first: "This post was changed while you were editing. Your draft is still here — check the latest version before you save." The **Latest version** is shown below the draft. Saving sends only the fields you changed, and changing only the title or tags no longer marks the text as edited.
  - For moderators: when only the title or tags of a post change, its existing text isn't checked against blocked words again.
- **"Allow deleting".** Forum channels have an **Allow deleting** switch in their permissions panel. When it's off, authors don't see a delete button on their own replies. People with "Moderate messages" can still delete any reply, and forum admins assigned in the forum's settings can now delete other people's replies in that forum. When an author deletes a whole post, all of its replies are deleted with it.
- **Archived posts can't be edited,** by anyone; unarchive it first. Saving an edit to a post that was archived meanwhile shows why and closes the editor.
- **Live updates.** Reply counts update on everyone's screen right away, and a post always shows the text the server has, after reloading, after someone else edits it and after reconnecting.

### Channel notes

- **Editing at the same time.** If two people edit the same note, the one who saves second sees a conflict message and keeps their draft instead of silently overwriting the first. If a note can't be loaded, you see a message with **Retry** instead of an empty note you could save over the real one.

### Voice and screen sharing

- **Show watched only** on the voice stage now hides the shares you haven't opened (the **Click to Load** tiles), including OBS (WHIP) streams and your own hardware-encoded share. The button appears only when there is something to hide.
- **Shares on connections that lose packets.** The server now keeps the packets a sharer sends again and resends missing packets to viewers from its own buffer, without asking the sharer again for every viewer. A share on such a connection no longer stays on "Connecting…" as easily. This covers shares from a web browser, from the desktop app without hardware encoding, and from OBS (WHIP).
- **HakoCap on a limited upload** (Windows desktop app). Keyframes are sent spread out over a short time instead of all at once, single frames are kept smaller on encoders that support it, and the share now lowers its bitrate step by step when your upload can't keep up and raises it again when the connection recovers. A share also starts at a lower bitrate and goes up after a few seconds.
- **`VOICE_RTX` (server setting, off by default).** With `VOICE_RTX=1` (in `data/.env` or the environment; restart the server after changing it), HakoCap shares from this desktop app can resend lost packets too, and browser shares use the same kind of resending. It is off by default because, when the upload is simply too slow for the share, it makes the share choppier and slower to start. With it off, the server behaves as before.

### Desktop app

- **Electron 45.** The desktop app moves from Electron 33, which no longer received security updates, to Electron 45.4.1.
- **Linux on Wayland.** On Wayland sessions the app runs as a native Wayland application: **F11** switches real full screen, the server right-click menu is a native menu, and the AppImage's launcher entry matches its window.
- **Screen sharing starts only after you choose** a source in the picker (or **Share this game** in the HUD). Only one source picker is open at a time, and cancelling it no longer shows an error.

## Bug Fixes

### Security

We recommend updating every server and desktop app.

- **Email and password links:** email verification links are tied to the address they were sent to; changing or clearing an account's email address makes its unused links stop working; admin-generated reset links stop working once the admin changes their password; link pages remove the code from the address bar and don't send it in the `Referer` header; the server log no longer contains links with a code. With Open or Invite Only registration, an email address sent with the registration is no longer saved; add one in account settings.
- **Current password attempts.** 5 wrong current passwords within 15 minutes in the same sign-in pause changing your password or email for up to about 15 minutes. You stay signed in and the account is not locked.
- **Heavy load.** The server limits how many password checks run at once, so many sign-in or registration requests no longer use up its memory; it answers "The server is busy checking passwords right now…" instead. It also closes connections that don't finish sending a request within 10 seconds or take more than 30 seconds to send their headers. Uploads and WebSocket connections are not affected.
- **Invite codes** can no longer be used more times than their limit, and a failed registration no longer uses one up.
- **Permission checks.** Writes that need a permission, and writes by signed-in members, now check the permission and the account again after the whole request has arrived; if the permission was removed, or the account was banned, deleted or signed out in the meantime, nothing is written. Granting and revoking permissions checks the acting member's own permissions again at the moment of writing.
- **IO app rooms follow channel access.** Members who lose access to an IO channel are removed from its room right away and no longer receive or send its content. Unlinking a user group from a channel also removes members who lose access from its voice room.
- **Forum posts:** several permission issues were fixed, including editing posts that a moderator deleted or locked, basing a post on a message from elsewhere, posting held-back copies after an account was suspended or signed out, and, with data left by an earlier version, certain posts showing content from outside their forum.
- **Link previews** are no longer created for links to the server's own host names (the built-in TURN hostname and the names in `ACME_DOMAIN` and `TLS_DOMAINS`).
- **Invisible** no longer reveals that someone is online (see Features), the server log is private, uploaded files and the built-in TURN server have new limits, and password reset links are limited per address (see "Before you update").
- **Desktop app:** strict certificate checks except for saved servers, camera, microphone and screen access only for saved servers, and screen capture only after you choose a source (see "Before you update" and Features).
- **Go and libraries.** The server is built with Go 1.27.4, which includes the fix for GO-2026-6859 in the HTTP server. The WebSocket library is updated to fix GO-2026-6278 (an invalid handshake now gets `426` instead of `400`), and the libraries for link previews, voice, TURN and cryptography and the web client's libraries are updated to fix publicly known vulnerabilities or to newer releases.

### Accounts and sign-in

- The email verification, password-change confirmation and password reset pages show success only when the server confirms it, and explain, in your language, when there have been too many requests, when your address is blocked or when the server has a temporary error, telling you the link hasn't been used yet.
- If you sign out and sign in with a different account in the same browser tab, you no longer briefly see the previous account's private groups, channels, direct messages, notifications or incoming calls. Switching accounts ends voice and calls in that tab.
- When **Password Change Verification** is on, an account with no verified email address changes its password right away.

### Connecting and reconnecting

- **No more endless loading.** If the server can't prepare your data, or none arrives within about 45 seconds, the app reconnects on its own, waiting longer each time (up to 3 minutes). If the database is briefly unavailable, the app reconnects instead of showing missing channels or unread counts.
- **Changes made while you connect,** such as nicknames, avatars, roles, voice channel members and channel changes, now show correctly once loading finishes. Known limitations: messages that arrive in the first second or two can leave an unread count one short or a direct message preview out of date until the next message, and screen sharing can briefly show the wrong state. When many people reconnect at once, someone who leaves a voice channel during those few seconds can stay in the voice sidebar for about 5 seconds (up to about 35).
- **Messages no longer disappear** when they arrive just as you switch channels or reconnect, in channels and direct messages. Messages edited while you were disconnected show as edited after you reconnect.
- If you press send before the app has finished loading after a reconnect, you see "Not connected — nothing was sent. Your message is still here." and your message stays in the input box.
- If your password is changed or your account is suspended while one of your devices is reconnecting, that device still gets the notice. If your permissions change while the app is loading, it reconnects to get them.

### Messages

- **Editing a message** waits for the server to confirm before the editor closes. If the edit is refused, your changes stay in the editor with the reason; if no answer comes within 15 seconds, the editor says it is unclear whether the edit was saved and keeps your draft.
- A reply can only answer a message that still exists in the same channel or direct message.
- When a message ID is reused for a message in a different place, the message is refused and the message list explains why; a real retry still gets the original message.
- While attachments are uploading, the sticker button is disabled and the font panel and @mention list close, so they no longer change what is being sent.

### Forum channels

- Moderator actions change only the fields they are about, pinning, reordering, locking or archiving a post that was just deleted reports that it doesn't exist, and pinning several posts at once no longer goes over the pin limit.
- In a locked post, members can no longer edit their replies (forum admins still can); in an archived post nobody can. Members excluded by **Who can post** can no longer reply through the API.
- Replies hidden by a moderator keep their content and attachments for admins. Deleting a forum channel also deletes its posts and settings, and the forum statistics no longer count posts in deleted channels.
- Pressing **Publish** again after a lost response no longer creates a duplicate post, and retrying a post or reply returns the original one. A rejected post no longer resets your posting interval in other forums, and replies through the REST API follow the posting interval.
- While a post is saving or publishing, its fields can't be edited for a moment, so text typed then is no longer lost. When the server has a temporary error, a post shows "Failed to load" and tries again instead of saying the post doesn't exist.
- When a moderator deletes a post, the confirmation reads "All replies will be deleted with it, and the content will be hidden."

### Channels and permissions

- After gaining or losing "Administrator", the sidebar adds or removes the private channels and groups only administrators can see, without a reload. When a channel is taken away, the text and attachments half-typed in its message box are discarded instead of being sent to the channel shown next.
- Members who were just added are also told when a channel disappears, so the sidebar no longer keeps a private channel they can no longer see.
- The Audit Log entry for a role change shows the old role and the new one; before, both sides showed the new role.
- If moving a channel or sub-group, renaming a group or making a group private fails, you see a message and the actual state is loaded again. When the database can't be read, channel and channel group changes fail with an error instead of being saved.

### Voice and screen sharing

- Joining the same voice channel again from the same tab no longer drops you from the voice room, and viewers' first frame is no longer delayed when a share is stopped and started again.
- When your camera fails to start, the voice panel says so. Turning the camera off or switching cameras while one is starting no longer leaves it running, and a request to stop a camera or share in a voice channel you aren't in is refused.
- When the server has already removed you from a voice room, starting a screen share or the camera is refused with the reason shown.

### Server administration

- **TURN Server tab** (Settings › Network): the status updates by itself while the tab is open, including changes made by another admin or by DDNS, and shows **Starting…** while the hostname is being resolved. Turning TURN off no longer reports a false failure, and a database error while reloading its settings keeps TURN as it is.
- Only one backup runs at a time. Saving forum settings writes the Audit Log entry together with the settings, and resetting all built-in IO apps is recorded even when some apps could not be reset.
- In the admin panel's WebSocket monitor, frames larger than 4 KB keep only their beginning, which saves a lot of memory on large servers.
- Email subjects with non-ASCII characters are encoded as RFC 2047, large uploads over HTTPS (HTTP/2) no longer leave temporary files behind, and expired email verification links are removed once a day.
- `rebuild.bat` no longer redirects its output into `hako.log`; it writes `hako.stdout.log` instead. `rebuild.sh` and `rebuild.bat` look for `hako.log` in the `DATA_DIR` set in `data/.env`.

## For developers and integrations

- **Registration while the server has no owner** needs `setup_code`; a missing or wrong code returns `403` `SETUP_CODE_REQUIRED` / `SETUP_CODE_INVALID`. `GET /api/registration-mode` includes `setup_code_required`.
- **Password rule errors** return `400` with `PASSWORD_TOO_SHORT`, `PASSWORD_TOO_LONG` or `PASSWORD_TOO_COMMON`.
- **Email links:** verifying an email and confirming a password change moved to `POST /api/auth/verify-email` and `POST /api/auth/verify-password-change` with the token in the body; the old `GET` requests return `410` `ENDPOINT_MOVED`. `PATCH /api/users/me` with `email` needs `current_password`. The `link` from `POST /api/users/:id/password-reset-link` is a path (`/reset-password#token=…`).
- **New errors and limits:** `SERVER_BUSY` (`503`, `Retry-After`); `409` `SETUP_ALREADY_DONE` when an owner was created meanwhile; `409` `EMAIL_CHANGED` when the account's email changed during the request; `429` `RATE_LIMITED` with `details.reason: current_password` for the current-password limit; `429` with `Retry-After` for sign-in, sign-up and password reset limits; `413` `PAYLOAD_TOO_LARGE` for JSON bodies over 1 MiB on member writes (8 MiB for notes and the orphan cleanup endpoints) and over 64 KiB on public endpoints; `408` `REQUEST_TIMEOUT` for bodies that aren't sent within 10 seconds. Unknown `/api/...` paths return `404` JSON instead of the web page.
- **Forums:** posts include `revision`, and `PATCH /api/forum/posts/:id` accepts `expected_revision` and returns `409` if the post changed. Replies to a message outside the thread, reused `client_msg_id`s and top-level forum `MSG_SEND`s are refused. New WebSocket event `FORUM_POST_REPLY_COUNT`, and messages in `MSG_SYNC` carry `edited_at`.
- **Notes:** `PUT /api/channels/:id/note` returns `409` for an existing note when `version` is `0` or missing.
- **Status:** `PATCH /api/users/me` accepts `if_status`, so a status change applies only if the current status matches.
- **Channels:** a `group_id` that names no channel group returns `400`; adding or removing channel group members without permission always returns `403` `access_denied`; several database failures (here and on the reset-password, email verification and password-change confirmation endpoints) now return `500` instead of an empty result or a different error.
- **Audit Log:** `GET /api/admin/audit-log` accepts `?limit=` (1–500, default 200).

## Notes

- **What to update:** most changes are in the server and the web client it provides, which the desktop app also shows. Electron 45, the certificate and permission changes, screen sharing, Wayland, the status ring, spell checking, image loading in the game HUD and the HakoCap changes need the desktop app updated, so update both.
- Desktop apps and servers on B2.6.62 find this update at dl.hakospace.com, with GitHub as the fallback.
- **Restoring a backup:** stop the server first. Delete the old database and its `-wal`, `-shm` and `-journal` files: by default `hako.db`, `hako.db-wal`, `hako.db-shm` and `hako.db-journal` in the data folder, or the files at `DB_PATH` if you set it. Then unzip the backup into the data folder; if you set `DB_PATH`, move `hako.db` from the backup to that path. After restoring, ask everyone to reload the pages they have open.
- **Privacy Policy 2026-11-26 (editorial update):** section 8 now points to the separate HakoSpace Website Privacy Notice for visits to hakospace.com and downloads from dl.hakospace.com. Because it is an editorial update, nobody is asked to accept it again. The EULA is unchanged (2026-10-16).
- Known limits: if the connection to a server drops, its status ring in the desktop app keeps its last color. On an upload that is too slow for a share, a HakoCap share can still stutter.
- The game HUD program bundled with the Windows desktop app is the same build as in B2.6.62; the native capture engine (HakoCap) is updated.
