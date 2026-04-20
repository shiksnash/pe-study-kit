# PE Study Kit Setup (Mac + iPhone)

## What is now included

- `index.html`: GitHub Pages entry file (same app content).
- `pe-study-kit.html`: local file copy of the same app.
- Staged progression: `Basic -> Intermediate -> Hard`.
- Coverage includes: statements, modeling, valuation, DCF, trading comps, LBO, merger model, diligence, industries, exits.
- Dynamic internet question refresh on the same core topics.
- Side LLM chat with provider presets (OpenRouter, Groq, OpenAI, Custom).

## Location

- `/Users/shikharnashine/Desktop/Finance Projects/PE Study Kit`

## Use on Mac

1. Open `index.html` (or `pe-study-kit.html`) in Safari or Chrome.
2. Keep it bookmarked in your browser.
3. Click `Next Question`.
4. Use `Refresh Net Questions` to pull fresh dynamic prompts.
5. Use `Show/Hide Answer` after attempting each question.

## LLM integration setup (inside the page)

1. In the right panel, set:
   - Endpoint (default OpenAI-compatible endpoint is prefilled)
   - Model
   - API key
2. Click `Save Settings`.
3. Type any concept question and click `Ask`.
4. For current question help, click `Ask about current question`.

Notes:
- API key is stored in your browser local storage on that device.
- On iPhone, repeat settings once unless your browser syncs local storage.

## Use on iPhone

### Option A (best): iCloud Drive
1. Put `pe-study-kit.html` into iCloud Drive (Desktop/Documents if synced).
2. On iPhone, open Files app -> iCloud Drive -> tap `pe-study-kit.html`.
3. In Safari, use Share -> Add to Home Screen.

### Option B: send to yourself
1. Send `pe-study-kit.html` via email/WhatsApp/Telegram.
2. Open on iPhone and tap "Open in Safari".
3. Add to Home Screen.

## "Agent on the side" workflow (dynamic)

1. Open a second chat thread in Cursor (or your preferred AI app).
2. For difficult questions, tap **Show/Hide Answer**.
3. Use **Ask about current question** in the LLM panel for concept breakdowns.

## Adaptive logic used by the app

- Tracks attempts, score history, topic performance, and current level.
- Promotes difficulty when rolling average is strong.
- Temporarily de-escalates if your recent performance drops.
- Prioritizes weaker topics and under-practiced areas.
- Mixes local curated questions + internet-refreshed concept prompts.

## 3-week execution standard (no flashcards)

- 90-150 minutes daily minimum.
- 10 adaptive questions per day.
- Speak answers out loud (timed at 60-90 seconds each).
- For score 1-2: run side-agent immediately, then retry that topic in same day.
- For score 3: revisit within 48 hours.
- For score 4-5: continue upward difficulty progression.

## Step-by-step implementation process (already done)

1. Converted static questionnaire into structured question objects.
2. Added metadata per question:
   - level
   - topic
   - concept tags
   - model answer bullets
   - side-agent prompt template
3. Added adaptive session engine:
   - score capture
   - rolling average difficulty adjustment
   - weak-topic weighted selection
4. Added progress tracking with browser local storage.
5. Added dashboard KPIs:
   - total answered
   - average score
   - current track
   - weakest topic
6. Added concept repair guidance based on your submitted score.
7. Added mobile-compatible UI for iPhone Safari and Mac browsers.

## If you want cloud sync across Mac and phone

- Option 1: Use iCloud tabs/bookmarks and open same file manually on each device.
- Option 2: Host this HTML on GitHub Pages (free) and use one URL across devices.
- Option 3: Put this HTML in any personal web host and open from both devices.

