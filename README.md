# Kamisage_bot

> A playful Telegram group bot that greets people in character, welcomes new members, summons a friend with a photo, notifies the crew when a video chat starts, and runs a number-guessing game.

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](./LICENSE)
[![Python](https://img.shields.io/badge/Python-3.8+-green.svg)](https://www.python.org/)

**What problem does it solve?** A Telegram group usually gets the same dry, generic bot replies. `Kamisage_bot` is a character-driven bot built for a specific friend group: it remembers (by user ID) who each regular is and answers in its own voice, plays a welcome/goodbye routine, can "summon" one member with a custom photo, pings the core members with a video when a group video chat starts, and runs a shared guessing game. It is a fun, private-group bot — not a general-purpose framework.

---

## Table of contents

- [Demo](#demo)
- [Features](#features)
- [How it works](#how-it-works)
- [Requirements](#requirements)
- [Installation](#installation)
- [Configuration](#configuration)
- [Commands](#commands)
- [Project structure](#project-structure)
- [Logs](#logs)
- [Contributing](#contributing)
- [License](#license)

---

## Demo


> **Some usage examples**

1) In any supergroup thread type '/hola' while the bot is active. See below.
<img width="432" height="196" alt="KamiSage Hola" src="https://github.com/user-attachments/assets/31c4ee0d-22c3-4d80-86e3-6fb9ec962e00" />


2) You can do the same by using '/menu' command and click on 'Hola' button. See below.
<img width="435" height="270" alt="Kamisage menu" src="https://github.com/user-attachments/assets/9a6a44df-3ec7-49ae-96bf-21b70b84806f" />

<img width="419" height="306" alt="KamiSage menu-hola-button" src="https://github.com/user-attachments/assets/9197ccd1-0a95-46d9-b496-173aaea7ad98" />

4) Enter '/AdivinaNumero' in any supergroup thread or directly to the bot's chat to start the guessing game. See some game outputs below.
<img width="411" height="382" alt="KamiSage - AdivinaNumero 1" src="https://github.com/user-attachments/assets/60ac0f4b-834f-480d-ba98-65b0d31cec2b" />
<img width="415" height="262" alt="KamiSage - AdivinaNumero 2" src="https://github.com/user-attachments/assets/38b21a5a-6bc8-49ed-9c0a-8d6eb9dd7cb5" />
<img width="415" height="245" alt="KamiSage - AdivinaNumero 3" src="https://github.com/user-attachments/assets/025268b3-cf0f-4c84-a3be-b9c2d362591e" />
<img width="430" height="400" alt="KamiSage - AdivinaNumero 4" src="https://github.com/user-attachments/assets/0204e1c5-2d55-4b76-8702-a4e44a2ed8f5" />

---

## Features

- **Character-driven greetings** — `/Hola` picks a random reply from a pool that depends on who is talking (creator, and four named regulars recognized by user ID), with a generic fallback for everyone else.
- **Welcome and goodbye messages** — new members get a random welcome from a pool; people who leave get a farewell.
- **`/Holo` — summon a member** — sends the `HoloSeñal.jpg` photo with your message to one specific user (currently hardcoded to Dania's ID).
- **Video-chat notification** — when a group video chat starts, the bot messages each core member individually with a notice plus the `InvitaciónDirectoFinal_001.mp4` video.
- **`/AdivinaNumero` — guessing game** — a shared `ConversationHandler` game: guess a number from 1 to 10,000. Private chats get 12 attempts; group chats are unlimited.
- **`/chatid` / `/id`** — reports the chat ID and forum topic ID (`message_thread_id`) to the console and logs, so you can find IDs to configure.
- **Interactive menu** — `/Menu` shows inline buttons for the greeting and the summon. Currently in expanssion.

> [!NOTE]
> The bot's replies are written in Spanish and deliberately humorous. If you reuse this for a different group, the text pools in `Listado_de_opciones.py` and the messages in `bot_main.py` / `JuegoAdivinaNumero.py` are the first things to rewrite.

---

## How it works

```
┌──────────────────┐        ┌─────────────────────────┐        ┌────────────────────┐
│  Telegram group  │ ─────▶ │   Kamisage_bot          │ ─────▶ │  Individual users  │
│  (members)       │        │   python-telegram-bot   │        │  (DMs, if enabled) │
└──────────────────┘        └─────────────────────────┘        └────────────────────┘
                                   │
        1. Handlers match commands, joins/leaves, video-chat starts, and the guessing game
        2. Greetings are picked at random from per-user pools in Listado_de_opciones.py
        3. /Holo and video-chat alerts send media files shipped in the repo
        4. The game keeps state (secret number, attempts left) in context.chat_data
```

1. The bot runs with `ApplicationBuilder().token(TOKEN).build()` and `app.run_polling()`.
2. `CommandHandler` / `MessageHandler` / `CallbackQueryHandler` dispatch: greetings, the menu, `/Holo`, `/chatid`, the "oye!" joke trigger, join/leave events, and video-chat starts.
3. The guessing game is a `ConversationHandler` (`per_user=False`, so the game is shared by the whole chat) that stays in the `ADIVINAR` state until the number is found, attempts run out, or someone runs `/abortar`.

---

## Requirements

- **Python** 3.1+
- **python-telegram-bot** 22.8 (the only dependency — see `bot_main.py`)

---

## Installation

```bash
# 1) Clone the repository
git clone https://github.com/DarkFireLight/Kamisage_bot.git
cd Kamisage_bot

# 2) Create a virtual environment (recommended)
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# 3) Install dependencies
pip install python-telegram-bot

# 4) Configure your environment variables (see Configuration below)
export BotToken="..."            # your bot token from @BotFather

# 5) Run the bot
python bot_main.py
```

On startup you'll see `Bot en funcionamiento... Presiona CNTL + C para terminar`.

## Configuration

The bot reads all of its settings from **environment variables** — nothing is hardcoded except the media filenames:

| Variable      | Type | Description |
|---------------|------|-------------|
| `BotToken`    | str  | The bot's token from [@BotFather](https://t.me/BotFather). |
| `DaniaID`     | int  | Telegram user ID of Dania — core member and the target of `/Holo` and a core member. |
| `SukumeID`    | int  | Telegram user ID of Sukume — a core member. |
| `ArthurID`    | int  | Telegram user ID of Arthur — a core member. |
| `MelissaID`   | int  | Telegram user ID of Melissa — a core member. |
| `CreadorID`   | int  | Telegram user ID of the creator — gets error reports and core-member alerts. |

> [!TIP]
> Don't commit real values. Use an `.env` file (loaded with `python-dotenv` — not currently wired up) or `export` them in your shell / process manager. Add any `.env` to a `.gitignore`.

### Finding user IDs

The easiest way to do it is the following:

- **Run the bot**: the bot previously must be into the super group. 
- **Ask the user to trigger '/hola' command**: the user must be into the super group first.
- **Check the logs**: in standard output and in logs file a set of user information is written/displayed including the user ID. After that, you can save it into a bash script in which you can export the value as a environment variable. (That's the way I do it and it's just a recommendation)

---

## Commands

Commands are registered case-sensitively, exactly as written below:

| Command | What it does |
|---------|--------------|
| `/start` | Greets the user in character ("Has despertado a una Diosa, humano…"). |
| `/Hola` | Personalized greeting based on who sent it (see Features). |
| `/Holo <message>` | Sends `HoloSeñal.jpg` plus your message to Dania. |
| `/Menu` | Shows an inline menu (Holi / Invocar a Dania). |
| `/chatid` or `/id` | Logs the chat ID and topic ID for the current chat. |
| `/AdivinaNumero` | Starts the guessing game (1–10,000). |
| `/abortar` | Quits the game early (only while a game is running). |

Other triggers:

- **New member joins** → random welcome message.
- **Member leaves** → farewell message.
- **Video chat starts** → the core members are notified individually, with the invitation video.
- **A message starting with `oye!`** (case-insensitive) → a joke reply from the bot.

---

## Project structure

| File | Description |
|------|-------------|
| `bot_main.py` | Entry point: handlers, greetings, `/Holo`, video-chat alerts, `/chatid`. |
| `JuegoAdivinaNumero.py` | The guessing game (`ConversationHandler`). |
| `Listado_de_opciones.py` | Pools of random reply texts (welcome, per-person greetings). |
| `LoggerMod.py` | Shared logging module. |
| `HoloSeñal.jpg` | Photo sent by `/Holo`. |
| `InvitaciónDirectoFinal_001.mp4` | Video sent when a video chat starts. |
| `LICENSE` | GPL-3.0 license. |

---

## Logs

`LoggerMod` logs greetings (user ID, first/last name, username) and errors from `/Holo` and the member notifications.

> [!WARNING]
> Logs contain user IDs and names. Review them before sharing screenshots or log files.

---

## Contributing

1. Fork the repo.
2. Create a new branch for your change: `git checkout -b my-change`
3. Test the flow in a private group first (greetings, game, alerts).
4. Commit with a clear message: `git commit -m "describe the change"`
5. `git push origin my-change` and open a **pull request**.

**Bug reports:** use [Issues](https://github.com/DarkFireLight/Kamisage_bot/issues).

> [!NOTE]
> There are no tests yet. If you add them, document how to run them here (e.g. `pytest`).

---

## License

Distributed under the **GPL-3.0** license. See [LICENSE](./LICENSE).

---

## Author

**David Padilla** — Costa Rica 🇨🇷

**email**: jesusdavid.lk@gmail.com
