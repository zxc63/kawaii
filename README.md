# kawaii

A Telegram assistant made of two parts:

- **Business Bot** (`business_bot_mod.py`): connects to a user's account through Telegram Business and works in their private chats. Built with aiogram 3 and the Telegram Bot API, runs on webhooks.
- **Userbot** (`userbot.py`): a lighter companion that runs directly on a personal account with Telethon.

## Features

**Protection**
- Anti-scam scoring of first messages from unknown contacts (job offers, crypto, phishing, money requests, links, inline buttons, executable files)
- Text normalisation against obfuscation (homoglyphs, zero-width characters, split letters)
- Optional filter that deletes suspicious first messages automatically
- Anti-dox protection: detects lookup-bot commands and removes the follow-up message
- Trusted and muted contacts, quiet hours, automatic "away" reply

**History**
- Anti-deletion: deleted messages are sent back to the owner
- Edit tracking with a "before / after" view
- Media archive with duplicate detection

**Text styles**
- Style modes that rewrite outgoing messages (kawaii, tsundere, leet, small caps, and more)
- Per-chat modes and shared modes between two users of the bot

**Interface**
- Inline-keyboard settings menu and a Telegram Mini App settings panel
- Mini App requests are verified with the Telegram WebApp HMAC signature
- Daily digest, data export, admin panel with statistics

## Architecture

| File | Description |
|---|---|
| `business_bot_mod.py` | Business Bot: handlers, protection logic, menus, Mini App, webhook server |
| `userbot.py` | Telethon userbot |
| `storage.py` | SQLite storage (local development) |
| `storage_pg.py` | PostgreSQL storage with the same interface |
| `render.yaml` | Deployment blueprint for Render |
| `requirements.txt` | Python dependencies |

Storage keeps active data in memory and writes changes to the database in batches every few seconds (write-behind). This keeps message handling fast even when the database is remote. The backend is chosen automatically: PostgreSQL if `DATABASE_URL` is set, SQLite otherwise.

## Setup

1. Install the dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Set the environment variables. Secrets are never stored in the repository.

   | Variable | Used by | Description |
   |---|---|---|
   | `BOT_TOKEN` | Business Bot | Token from @BotFather (Business Mode enabled) |
   | `WEBHOOK_SECRET` | Business Bot | Random secret for webhook requests |
   | `WEBHOOK_URL` | Business Bot | Public URL of the server (on Render it is detected automatically) |
   | `DATABASE_URL` | Business Bot | PostgreSQL connection string (optional) |
   | `ADMINS` | Business Bot | Comma-separated Telegram IDs of administrators |
   | `TZ_OFFSET` | Business Bot | Time zone offset in hours (default 2) |
   | `API_ID`, `API_HASH` | Userbot | Credentials from my.telegram.org |

3. Run:
   ```bash
   python business_bot_mod.py   # Business Bot (polling if no WEBHOOK_URL is set)
   python userbot.py            # Userbot
   ```

To deploy on Render, connect the repository and use the included `render.yaml`.

## Technologies

Python 3.12, aiogram 3, Telethon, aiohttp, PostgreSQL, SQLite, Render
