# Changelog

Python and Node.js are released together with the same version number.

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
