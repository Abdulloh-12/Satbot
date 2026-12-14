# SAT Telegram Bot

Uzbek-language SAT Telegram bot with referral system, leaderboards, and admin tools.

## Setup

### 1. Environment Variables

Create `.env` file:
```bash
BOT_TOKEN=your_bot_token
ABDULLOH_ID=owner_telegram_id
USTOZ_ID=teacher_telegram_id
EXTRA_ADMIN_IDS=id1,id2,...
DB_PATH=data/bot.db
LOG_FILE=data/bot.log
BOT_LINK_USERNAME=bot_username
SEED_CHANNEL=@satuzbekistan
SUPPORT_USERNAME=support_username
TEACHER_CONTACT=teacher_username
KEEP_ANCHOR=0
WEBAPP_URL=
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the Bot

```bash
python -m bot
```

## Windows Deployment

1. Install Python 3.12+
2. Install dependencies: `pip install -r requirements.txt`
3. Create `.env` file with your credentials
4. Run with: `python -m bot`

To run as service, use Task Scheduler or create a batch script.

## Ubuntu AWS Deployment

1. SSH into server
2. Install Python and pip
3. Clone repository
4. Install dependencies: `pip install -r requirements.txt`
5. Create `.env` file
6. Install systemd service (see `deploy/xodiyev-bot.service`)
7. Enable and start: `sudo systemctl enable xodiyev-bot && sudo systemctl start xodiyev-bot`

## Features

- **User flow**: greeting -> subscription -> captcha -> name -> menu
- **User menu**: Loyihada qatnashish, Taklif havolasi, Sovg'alar, Kabinit, Reyting, Tanlov g'oliblari, Texnik yordam, Adminga murojaat
- **Admin panel**: Statistika, Reklama, Sovg'alar, Tanlov g'oliblari, Kanal, Foydalanuvchilar, Adminlar, user view
- **Owner editor**: Bot tahrirlash with 12 windows (some features in progress)
- **Referral system**: Points for inviting friends
- **Screen manager**: Clean chat with one active screen per user

## Current Status

- ✅ Core functionality implemented
- ✅ User screens working
- ✅ Admin panel cards implemented
- ✅ Owner editor entry implemented
- ⚠️ Some owner windows show "Tez orada" (in progress)
- ⚠️ Admin CRUD operations simplified
- ⚠️ Full subscription/captcha flow simplified

## Quality Gates

- `python -m compileall bot` ✅
- `ruff check .` ✅
- `pytest -q` ✅ (11 tests passed)
- `python qa/dump_screens.py` ✅ (screen dump working)

## License

Private project.
