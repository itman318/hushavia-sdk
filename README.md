# Hushavia SDK

The official libraries for building [Hushavia](https://hushavia.com) bots, in **Python** and **Node.js**.

```bash
pip install hushavia      # Python 3.9+
npm install hushavia      # Node.js 18+
```

```python
from hushavia import Bot

bot = Bot()  # reads the key from HUSHAVIA_KEY

@bot.command("start")
async def start(msg):
    await msg.reply("Hello! Pick one:", buttons=[[("Gold", "pick:gold"), ("Silver", "pick:silver")]])

@bot.button(prefix="pick:")
async def picked(press):
    await press.edit("You picked " + press.data.split(":")[1])

bot.run()
```

```js
const { Bot } = require('hushavia');
const bot = new Bot(); // reads the key from HUSHAVIA_KEY

bot.command('start', (msg) =>
  msg.reply('Hello! Pick one:', { buttons: [[['Gold', 'pick:gold'], ['Silver', 'pick:silver']]] }));
bot.button({ prefix: 'pick:' }, (press) => press.edit('You picked ' + press.data.split(':')[1]));

bot.run();
```

## What's inside

- Handlers for commands, messages, button presses, inline search, mini app data and any other event
- Filters (`F.text.startswith("buy")`), routers, middleware and plugins
- Conversations in steps, kept in memory, a file or Redis
- Scheduled jobs: every few minutes, daily at a time in any time zone, once later, named timers
- Text, buttons, keyboards, photos, files, video, audio, voice, round videos, albums, polls, live locations, dice, contacts, sticker packs
- Groups and channels: admins, mute, limits for one member, remove, promote, join requests, invite links, photo, title, what members may send
- Coin invoices and refunds, Login with Hushavia, mini app launch checks
- Long polling or signed webhooks, ordered per chat, retries, clean shutdown
- Menus with pages, translations, a test bot that needs no server, `init` to start a project

No dependencies.

## Documentation

- **Library guide:** https://hushavia.com/developers/library/
- **Bot API reference:** https://hushavia.com/developers/
- **Developer Console** (keys and logs): https://hushavia.com/developers/console/

## Repository

| Folder | |
|---|---|
| `python/` | The Python package (`hushavia` on PyPI) |
| `js/` | The Node.js package (`hushavia` on npm) |
| `tests/` | Tests that need no server: `python3 tests/sdk_python_unit.py`, `node tests/sdk_js_unit.cjs` |

Found a bug or want a feature? [Open an issue](https://github.com/itman318/hushavia-sdk/issues).
Security problems: please don't open a public issue — see [SECURITY.md](SECURITY.md).

## License

MIT
