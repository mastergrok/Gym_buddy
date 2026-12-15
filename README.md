# Gym Buddy

Telegram Mini App for logging a gym session. It is a single static page (no build) served by GitHub Pages from the root of `main`:

**https://mastergrok.github.io/Gym_buddy/**

GitHub Pages uses the repository name as written (`Gym_buddy`). The lowercase path `https://mastergrok.github.io/gym_buddy/` is not served.

Open the URL above for the default session. The page adds `v` (the build id in `app-version.json`) to its own URL, keeping `p`, `pt` and Telegram’s hash, so a Mini App that has already loaded this file fetches the next build instead of staying on a cached `index.html`. Finished sets, edits and the running rest timer are stored in `localStorage`, keyed by the programme, so closing the page does not drop progress. The clock beside the title is that saved session time. **Remise à zéro** asks for confirmation, then sets the clock back to 0 and saves the new start for this programme. **Terminer** stops the clock, clears that saved state, and opens the end screen. **Envoyer** sends the session.

## Programme query param `p`

`p` is the [base64url](https://datatracker.ietf.org/doc/html/rfc4648#section-5) encoding (UTF-8 JSON, no padding) of:

```json
{
  "title": "Poussée",
  "exercises": [
    {"name": "Développé couché barre", "sets": 4, "reps": 10, "weight": 60, "unit": "kg", "rest": 120},
    {"name": "Dips", "sets": 4, "reps": 10, "rest": 90},
    {"name": "L-sit", "sets": 4, "seconds": 15, "rest": 60}
  ]
}
```

- `sets`, `reps` and `seconds` are exact numbers. Never send a range.
- Use `reps` for repetitions. For a hold, omit `reps` and send `seconds` instead. A hold shows **⏱ Chrono**: a 3-2-1 get-ready (beep, and Telegram `HapticFeedback` when the Mini App provides it), then a countdown of that set’s seconds. At zero the set is ticked and the rest timer starts. Tapping the set still validates it directly, without waiting.
- `weight` is optional. `unit` defaults to `kg` when `weight` is set (`kg par bras` is a valid unit).
- `rest` is the rest after a completed set, in seconds.
- The page does not add a warm-up block. Put only the work you want logged.

If `p` is missing or not valid JSON of that shape, the page loads this default session (title `Séance`):

| Exercice | Cible | Repos |
| --- | --- | --- |
| Développé couché barre | 4 × 10 · 60 kg | 120 s |
| Dips | 4 × 10 | 90 s |
| Développé militaire haltères | 3 × 12 · 17.5 kg par bras | 90 s |
| Élévations latérales haltères | 3 × 12 · 10 kg | 60 s |
| Pike push-ups | 3 × 10 | 60 s |
| L-sit | 4 × 15 s | 60 s |
| ATR libre | 5 × 10 s | 60 s |

Encode in Node:

```js
const p = Buffer.from(JSON.stringify(programme)).toString('base64url');
const url = 'https://mastergrok.github.io/Gym_buddy/?p=' + p;
```

Example (bench + L-sit): <https://mastergrok.github.io/Gym_buddy/?p=eyJ0aXRsZSI6IlBvdXNzw6llIiwiZXhlcmNpc2VzIjpbeyJuYW1lIjoiRMOpdmVsb3Bww6kgY291Y2jDqSBiYXJyZSIsInNldHMiOjQsInJlcHMiOjEwLCJ3ZWlnaHQiOjYwLCJ1bml0Ijoia2ciLCJyZXN0IjoxMjB9LHsibmFtZSI6Ikwtc2l0Iiwic2V0cyI6NCwic2Vjb25kcyI6MTUsInJlc3QiOjYwfV19>

## Reply-keyboard `web_app` button

`Telegram.WebApp.sendData` only works when the Mini App is opened from a **reply-keyboard** button (`KeyboardButton` with `web_app`). It does not work from the menu button, an inline button, a direct link, or a normal browser. Outside that button the page shows the JSON and a **Copier** button instead of calling `sendData`.

```python
from telegram import KeyboardButton, ReplyKeyboardMarkup, WebAppInfo

url = "https://mastergrok.github.io/Gym_buddy/?p=" + p
markup = ReplyKeyboardMarkup(
    [[KeyboardButton(text="Séance", web_app=WebAppInfo(url=url))]],
    resize_keyboard=True,
)
await bot.send_message(chat_id, "Lance la séance", reply_markup=markup)
```

Raw Bot API `reply_markup`:

```json
{
  "keyboard": [[{
    "text": "Séance",
    "web_app": {"url": "https://mastergrok.github.io/Gym_buddy/?p=..."}
  }]],
  "resize_keyboard": true
}
```

The bot then receives `message.web_app_data.data`: a JSON string of at most 4096 bytes.

## Payload

```json
{
  "type": "gym_session",
  "title": "Séance",
  "started": "2026-11-12T11:00:00.000Z",
  "duration_s": 1234,
  "comment": "Facile, sauf les dips. Série 3 sautée, épaule fatiguée.",
  "photos": ["Tirage horizontal poulie basse"],
  "gif_redo": ["Développé couché barre"],
  "exercises": [{
    "name": "Développé couché barre",
    "target": "4 × 10 · 60 kg",
    "sets": [{"done": true, "reps": 10, "weight": 60}]
  }]
}
```

`comment` is the optional note from the end screen (ease, shape, fatigue, skipped sets and why). It is always present and may be `""`.

`photos` is the display names of exercises whose load photo uploaded successfully, in programme order. It is always present and may be `[]`. Image bytes are not included.

`gif_redo` is the display names of exercises whose 🔄 **Refaire le GIF** button was tapped, in tap order, without duplicates. It is always present and may be `[]`. The button reloads that exercise’s GIF from scratch (the name-to-file match runs again, then the file is fetched with a cache-busting URL). The same names stay in a list on the session screen, saved in `localStorage`, until the summary is copied or `sendData` succeeds. The reloaded GIF itself is kept in IndexedDB for that asset version so a reload of the page still shows it.

Holds use `seconds` instead of `reps`. `weight` is omitted when the set has none. If that object would exceed 4096 bytes, keys are shortened (`t`, `n`, `s`, `d`, `e`, and per set `ok`, `r` or `sec`, `w`), then targets (`g`) are dropped, then sets are removed from the end until it fits. `comment`, `photos` and `gif_redo` keep their names. A comment that would push the payload past 4096 bytes is cut from the end until it fits; sets are dropped only after that comment is empty. `gif_redo` names are dropped from the end only after that still does not fit, and photo names only after the redo list is empty.

## Load photos

Each exercise card has a camera button (📸). Tapping it opens the phone camera through `<input type="file" accept="image/*" capture="environment">`, including inside Telegram’s iOS webview. The photo is scaled so the long side is at most 1280 pixels, encoded as JPEG at quality 0.8, and uploaded immediately (not via `sendData`, which is limited to 4096 bytes):

`POST https://tg-relay.alexandre-garniron.workers.dev/photo/gym`

`Content-Type: multipart/form-data` (boundary set by the browser). Fields:

| Field | Value |
| --- | --- |
| `photo` | JPEG blob, filename `photo.jpg`, part type `image/jpeg` |
| `exercise` | Exercise display name, as shown on the card |
| `session` | `<title> · <started>` — the session title and the same ISO-8601 `started` timestamp as the payload above |
| `init_data` | `Telegram.WebApp.initData`, the raw string. It is empty outside Telegram, and also empty when the Mini App is opened from a reply-keyboard `web_app` button — the launch this page uses. |
| `pt` | Photo token from the `pt` query param, or the last one saved in `localStorage` under `gym_pt`. Format `<user_id>.<exp_unix_seconds>.<hex hmac>`, minted by the bot on the keyboard-button URL. Sent again when a stored photo is retried. |

The camera icon stays on the button. A response of HTTP 2xx and JSON `{ "ok": true }` adds a green ✓. Any other outcome adds a red ! and keeps the file: the original is written to IndexedDB (`gymbuddy-photos`) as soon as it is chosen, then replaced by the JPEG when scaling succeeds. Tapping the warning sends that saved file again and does not open the camera. The stored file is removed when the summary is copied or `sendData` succeeds. The upload sends both `init_data` and `pt`. Any outcome other than HTTP 2xx and `{ "ok": true }` leaves the red ! and shows the relay’s `error` string under the target. The worker must send `Access-Control-Allow-Origin` for `https://mastergrok.github.io`, or the Mini App cannot read `{ "ok": true }` and will show the warning even if the photo arrived.
