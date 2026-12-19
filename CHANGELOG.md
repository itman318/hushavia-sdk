# Changelog

Python and Node.js are released together with the same version number.

## 0.7.0
- Business accounts: `@bot.business_message` (`bot.businessMessage`), `msg.reply()` answers as the person;
  `business_connection`, `post_story`, and `business=` on `send` and `typing`
- Message effects: `send(..., effect="confetti" | "hearts" | "balloons" | "fireworks")`, `msg.effect`
- Coin gifts from the owner's monthly budget: `send_gift`, `gift_budget`
- Paid photos and videos: `send_paid`, `paid_buyers`, `msg.paid`, and the `paid_purchase` event
- Channel promotions: `boosts` and the `boost` event

## 0.6.0
- `limit`: what one member may send (media, voice, polls, stickers, links), for a while or until lifted
- Sticker packs: `create_sticker_pack`, `add_sticker`, `remove_sticker`, `sticker_pack`, `delete_sticker_pack`, `send_sticker`
- `profile_photos`: a person's profile photo, as their privacy allows
- `msg.dice` and `msg.sticker` on messages

## 0.5.0
- Invite links: `create_invite` (name, end time, number of people), `invites`, `revoke_invite`, `new_primary_invite`
- Group settings: `set_title`, `set_description`, `set_photo`, `remove_photo`, `set_permissions`
  (media, voice, polls, stickers, links)
- Live location: `send_place(..., live_minutes=15|60|480)`, `update_place`, `stop_place`
- `send_dice` (🎲 🎯 🎳 🏀 ⚽ 🎰, the value is picked by Hushavia) and `send_round_video`

## 0.4.0
- A function for every Bot API method (`get_commands`, `admins`, `promote`, `answer_join` …)
- Groups: promote and demote with chosen rights, mute (0 lifts it), remove, let back in, leave
- Audio albums; `send_video`, `send_audio`, `send_voice`, `replace_media`
- `Menu` with pages, `I18n` translations, `TestBot` for tests without a server, plugins
- `python -m hushavia init` / `npx hushavia init` to start a project

## 0.3.1
- A slow-down longer than a minute comes back as the error (with `retry_after`) instead of a long wait

## 0.3.0
- Events from one chat are handled in order; polling moves on only after the handlers finish
- Sends reuse the same id on retries, so a message is never sent twice
- `RedisStorage`; named timers that survive restarts (`schedule`)
- Files are streamed from disk; clean shutdown (`stop`, `drain`)

## 0.2.0
- Filters (`F`), routers, middleware
- Conversations in steps (`State`, `States`, `FileStorage`)
- Scheduled jobs: `every`, `daily` (time zones), `later`

## 0.1.0
- First release: handlers, buttons, polling and webhooks, coin invoices, Login with Hushavia
