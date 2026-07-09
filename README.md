# Gatekeeper — Telegram Subscription Bot

Auto-manage a paid private Telegram group. Users pay via UPI, upload a screenshot, admin
approves in DM, and the bot handles invites, reminders, and auto-kick on expiry.

**Your bot on Telegram:** https://t.me/Daddyasmrbabybot

---

## Features
- `/start`, `/plans`, `/status`, `/help` bot commands
- 30-day plan (₹55) + 5-minute test plan (₹1) — auto-generated UPI QR
- User uploads payment screenshot → admin gets DM with **Approve / Reject** buttons
- On approve: one-time group invite link is DM'd to user, subscription starts
- 2-day-before expiry reminder DM (for the 30-day plan)
- Auto-kick from group on expiry + notification DM
- Never posts messages inside the group — DMs only
- Tiny FastAPI `/health` endpoint for Render's health check

---

## Files
| File | Purpose |
|---|---|
| `main.py` | Bot + FastAPI server (single file, everything runs here) |
| `requirements.txt` | Python deps |
| `.env.example` | Copy to `.env` and fill in values |
| `render.yaml` | Render "Blueprint" for one-click deploy |
| `Procfile` | Fallback start command |
| `.gitignore` | Ignore `.env` etc. |

---

## Deploy on Render (free, 24×7 with tiny caveat)

### Step 1 — Get a free MongoDB (2 min)
Render doesn't include MongoDB. Sign up for **MongoDB Atlas free tier**:
1. https://cloud.mongodb.com → Sign up → Create a free **M0** cluster
2. **Database Access** → Create user (remember the password)
3. **Network Access** → Add IP → **Allow from anywhere** (`0.0.0.0/0`)
4. **Connect** → Drivers → Copy the connection string (looks like `mongodb+srv://user:pass@cluster0.xxxxx.mongodb.net/?...`)

### Step 2 — Push these files to a GitHub repo
```bash
git init
git add .
git commit -m "gatekeeper bot"
gh repo create gatekeeper-bot --private --source=. --push
# or push manually to a new github repo
```

### Step 3 — Deploy on Render
1. https://dashboard.render.com → **New** → **Web Service**
2. Connect your GitHub repo
3. Render auto-detects `render.yaml`. Confirm **Free** plan.
4. Set the following **Environment Variables** in the Render dashboard:

| Key | Value |
|---|---|
| `TELEGRAM_BOT_TOKEN` | `8827993168:AAGWlaNKap_wX5dvWdetmpw3PrpPKrHMLdI` |
| `ADMIN_TELEGRAM_ID` | `5415893481` |
| `GROUP_ID` | `-1004240051866` |
| `UPI_ID` | `Q104079253@ybl` |
| `UPI_PAYEE_NAME` | `Admin` |
| `MONGO_URL` | *(paste your MongoDB Atlas string)* |
| `DB_NAME` | `gatekeeper` |

5. Click **Create Web Service**. First build takes ~3 minutes.
6. Once you see `Telegram bot started successfully.` in logs — you're live.

Render will give you a URL like `https://gatekeeper-bot-xxxx.onrender.com` — this is the **server URL** (used only for the `/health` check). Your users always go to **`t.me/Daddyasmrbabybot`**.

### Step 4 — One-time Telegram setup
1. Add `@Daddyasmrbabybot` to your private group **as an Admin** with:
   - ✅ **Invite Users via Link**
   - ✅ **Ban Users**
2. Open a DM with the bot from your admin account (@xdaddy69) and press **Start** — needed so the bot can DM you approvals.

---

## ⚠️ About "24×7 lifetime" on Render's free plan
Render's free web service **sleeps after 15 minutes of no HTTP traffic**. To keep it awake truly 24×7, you have two options:

**Option A — Free (recommended)**: Use **UptimeRobot** (free) to ping your Render URL every 5 minutes.
1. Sign up at https://uptimerobot.com (free)
2. Create a new HTTP(s) monitor
3. URL: `https://gatekeeper-bot-xxxx.onrender.com/health`
4. Interval: 5 minutes
Done. Bot never sleeps.

**Option B — Paid**: Upgrade Render to Starter ($7/mo) — no cold starts, guaranteed 24×7.

---

## Run locally
```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # fill in real values
python main.py
```

## Bot commands cheat-sheet
- `/start` — welcome + plans
- `/plans` — show plans
- `/status` — user's subscription status
- `/help` — command list

## What happens end-to-end
```
User → /start → picks ₹55/30d
     → gets UPI QR + amount in DM
     → pays via UPI, sends screenshot in DM
Bot  → forwards screenshot to admin DM with [Approve][Reject]
Admin→ taps Approve
Bot  → creates one-time group invite → DMs user
User → joins group
...30 days pass, 2 days before expiry...
Bot  → DMs user "expires in 2 days"
...expiry hits...
Bot  → kicks user + DMs "expired"
```

No messages are ever sent inside the private group.
