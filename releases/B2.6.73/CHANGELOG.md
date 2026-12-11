# HakoSpace B2.6.73

Release date: 2026-12-11 (UTC)

This pre-release builds on B2.6.72-pre; the current stable release is still B2.6.70. Opening an older post in a busy forum channel shows all of its replies, and forum replies posted by bots or through the API appear right away. If the message you're replying to is deleted, the reply is cancelled and what you typed stays. After a server restart you can rejoin voice right away, and direct messages show the other person's new name and avatar without a reload. In the game HUD, the panel shows every image in a message, opens them in a full-screen viewer and shows reply quotes. The server is also built with an updated Go toolchain that fixes security issues, so we recommend updating.

## Security fixes

- **Go toolchain and networking library.** (#504) The server is now built with Go 1.27.5 and `golang.org/x/net` v0.64.0, which fix several publicly disclosed vulnerabilities in the Go standard library and in that library. We recommend updating the server. You won't notice any change in how it works.

## Forums

- **Replies to older posts.** (#501) In a busy forum channel, opening an older post now shows all of its replies, with their reactions. Before, replies older than the channel's latest 200 messages didn't show, even after a reload. New replies, edits, reactions and deletions in an open post still show up live, and a reply deleted while you were disconnected no longer comes back after you reconnect. If the replies can't all be loaded, the app keeps retrying in the background, and after three failed tries it shows "Couldn't load all the replies to this post, so the replies shown may be incomplete. It keeps trying in the background; there's nothing you need to do."
- **Replies from bots and the API.** (#503) A forum reply posted by a bot or through the API now shows up right away, once, for people who have that post open. Before, it showed only after reopening the post or at the next sync.
- **Edit when editing is turned off.** (#502) When an admin turns off editing in a forum channel's settings, your own replies no longer offer Edit, neither as the button shown when you point at them nor in the long-press menu, and it comes back as soon as editing is turned on again. Before, Edit was still offered and the change was refused when you saved it. Editing the post itself isn't affected, and the reply box still follows the channel's sending setting.

## Messages

- **Replying to a message that gets deleted.** (#505) If someone deletes the message you're replying to, the reply quote above the message box goes away, what you typed stays, and the app shows "The message you were replying to was deleted, so the reply was cancelled. Your draft is still here and will send as a normal message." In a forum post, the draft is posted as a reply to the post instead. Before, the quote stayed and sending was refused. This works in text channels, direct messages and forums, also when the message is deleted while your attachments are uploading. An image viewer or long-press menu open on that message closes as well.

## Voice

- **Rejoining after a server restart.** (#500) After the server restarts, for example when it's updated, people who were in a voice channel leave it on their side within about 2 seconds of reconnecting, with the leave sound, and clicking the voice channel joins it directly. Before, this took about 15 seconds, and clicking the channel in that time asked "Leave Voice Channel?". A "Leave Voice Channel?" prompt opened while the server was down closes by itself once the server is back. You aren't put back into voice automatically.

## Direct messages

- **Names and avatars.** (#499) When the person you're messaging changes their nickname, avatar or avatar border, the direct message list, the conversation header, the call bar and the incoming call window update right away. Before, they kept showing the old ones until you reloaded.

## Game HUD

- **All images in the panel.** (#506) When you open the game HUD panel, messages show all of their images; images in earlier messages load as you scroll to them. Clicking an image opens it full screen, where you can switch between images, zoom and drag; unlike in the app, the viewer has no **Download** or **Open original** buttons. Replies show a quote line above them. During play, the HUD still shows only the first image and "+N".

## For developers and integrations

- `GET /api/forum/posts/:id/thread` accepts `depth` up to 26 (was 20), the deepest level a reply can be written at; the default is unchanged. Live messages in the response include `reactions`, in the same form as sync and history; placeholder rows for deleted replies don't. If reactions can't be read, it returns `500` `INTERNAL_ERROR`. (#501)
- Clients now add the `message` carried by `FORUM_POST_REPLY` to an open post, so replies posted with `POST /api/forum/posts/:id/reply` show up live; the event itself is unchanged. (#503)
- The protocol version is unchanged.

## Known issues

- If the message you're replying to is deleted while you're disconnected, the reply quote may still be there after you reconnect, and sending is refused. Cancel the reply or reload the page, then send again. (#505)
- Forum posts and replies created by bots or through the API don't mark the channel as unread or notify mentions for people who don't have that forum channel open.
- In the game HUD panel, if the images around the messages you're viewing add up to more than 128 MB, for example a dozen large GIFs without previews, the extra ones show as too large, and some of them may be downloaded again as you scroll. (#506)
- In the desktop app, if you stop a game HUD share within about a second of pressing Share, the screen picker can open over the game and stay there until you close it or choose something. (#491)

## Notes

- Update both the server and the desktop app. The forum, message, voice and direct message changes are in the web client, which the server provides to browsers and the desktop app. The game HUD panel change needs both an updated server and the updated desktop app, which includes the rebuilt game HUD. Electron (45.5.0) and the HakoCap screen capture engine are the same as in B2.6.72-pre.
- After the server is updated, reload web pages and desktop app windows that were already open so they get the new web client.
- There are no database changes in this version.
- While you're in voice, the desktop app keeps the images the game HUD shows in a temporary folder on your computer. The limit for one voice session grows from 256 MB to 384 MB, and the folder is cleared when you leave voice.
- If you build the server from source, use Go 1.27.5 or later.
- Docker image: `ghcr.io/hakospace/hako:B2.6.73-pre`, also tagged `:pre`. It's built with Go 1.27.5.
