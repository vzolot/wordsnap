# WordSnap

Snap a word from any chat, and spaced repetition does the rest.

WordSnap is a Telegram bot and Mini App for learning foreign languages through context with AI.
You add a word once by typing it, sending a photo or screenshot, or recording a voice message.
WordSnap explains the word, finds a picture for it and brings it back for review at the right time.

- Bot: [@WordSnapBot](https://t.me/WordSnapBot)
- Mini App: [t.me/WordSnapBot/app](https://t.me/WordSnapBot/app)
- Website: [wordsnap.app](https://wordsnap.app)

## How it works

1. **AI word card.** Each new word goes through `gpt-4o-mini`. It returns a translation, part of speech, difficulty, three example sentences with usage notes and a memory tip. Results are cached, so repeated words cost nothing.
2. **Picture.** A matching photo comes from Unsplash.
3. **Spaced repetition.** Reviews are scheduled with SM-2. The interval grows when you remember a word and shrinks when you forget it. A word counts as mastered once its interval reaches 21 days.
4. **Reminders.** During the day, in the user's time zone, the bot sends a word that is due for review. It sends at most about three pushes a day, at least five hours apart, and only when words are due.

Words can also come from:

- **Photos and screenshots.** A vision model picks out up to 8 words in the target language, and you add each with one tap.
- **Voice messages.** Whisper transcribes the message, and the same extractor suggests words.
- **Song lyrics and theme packs.** You can add the words one by one, or all at once.

## Review modes

All three modes feed the same SM-2 scheduler:

- **Cards.** Flip a card and rate it: forgot, hard or easy.
- **Quiz.** Pick the right translation out of four options.
- **Spelling.** See the translation and type the word. Diacritics are ignored.

Streaks, XP tiers and a per-language leaderboard keep the habit going.

## For teachers and schools

WordSnap also runs as a white-label platform. A teacher or language school gets its own branded bot and Mini App with its own decks, groups, lessons and students. Each tenant's data is isolated. The teacher's cabinet shows each student's progress word by word.

## Stack

| Layer | Technology |
|---|---|
| Backend | Python 3.12, FastAPI, aiogram 3, SQLAlchemy 2 |
| Mini App | React 19, Vite, Telegram WebApp SDK |
| Database | PostgreSQL (Supabase) with row-level security |
| AI | OpenAI `gpt-4o-mini` (word cards, vision), Whisper (voice) |
| Hosting | Railway (API, bot, schedulers), Vercel (Mini App) |
| Observability | Sentry, PostHog |

The UI is available in English, Ukrainian, Spanish, Polish, German and French.

## Repository layout

```
backend/   FastAPI app, Telegram bot, schedulers, migrations, tests
miniapp/   React Mini App (Vite)
public/    static pages (privacy policy, open-in-Telegram)
docs/      operator and white-label notes
scripts/   maintenance scripts
```

## Running locally

Tests need no keys:

```bash
cd backend
pip install -r requirements.txt
pytest
```

The variables the app needs are listed in `.env.example`. The tracked `.env` is encrypted with [dotenvx](https://dotenvx.com), so keep your own keys in environment variables or an untracked file and never commit them in plain text.

```bash
cd miniapp
npm install
npm run dev
```

The Mini App only gets user data when it runs inside Telegram. The API checks the signed Telegram `initData` on `/api/*` requests. The exceptions are the payment callback, which is verified by its own signature, and the landing page's lead form.
