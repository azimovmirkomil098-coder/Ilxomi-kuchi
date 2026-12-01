# BotForge — pulli Telegram bot-konstruktor

Shablonlar: 📈 SMM, 🎬 Kino, 🌸 Anime, ⭐ Stars/Premium (+gift, oʻyin donat), 🛍 Doʻkon, 📝 Mock test, 🎞 Video, 🤖 AI suhbat.

## Lokal ishga tushirish

```bash
pip install -r requirements.txt
export BOT_TOKEN="asosiy_bot_tokeni"
export ADMIN_IDS="telegram_id"
python botforge_bot.py
```

## Render

Render Blueprint (`render.yaml`) orqali Web Service yarating. Build command — `pip install -r requirements.txt`, start command — `python botforge_bot.py`. Render dashboard’da `BOT_TOKEN` va `ADMIN_IDS` environment qiymatlarini majburiy kiriting. AI funksiyalari uchun ixtiyoriy `AI_API_KEY`, `AI_PROVIDER`, `AI_MODEL`, `AI_BASE_URL` ni sozlang.

## Fayllar

- `botforge_bot.py` — asosiy bot va platforma admini
- `core.py` — maʼlumotlar bazasi, shablonlar va AI klient
- `child.py` — mijoz botlari, admin panel va savdo
- `media.py` — kino/anime katalogi, postlar va rejalashtirish
- `extras.py` — mock test, video va AI suhbat

## Muhim

- Bot tokenlarini hech qachon repoga yozmang; faqat muhit oʻzgaruvchilarida saqlang.
- Majburiy obuna va post kanallari uchun botni tegishli kanalga admin qiling.
- Zaxira fayllarda bot tokenlari boʻlishi mumkin; begonalarga bermang.
- Video yaratish uchun ffmpeg mavjud boʻlishi kerak (Dockerfile oʻrnatadi).
