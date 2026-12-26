# Reference: Voice OTP calls with VobizXML and Python

The details behind this example. To set it up and run it, start with the [README](./README.md).

## How it works

Your application posts a phone number to `/send-otp`. The service generates a
six-digit code, stores it against that number with a five-minute expiry, and calls
the Vobiz create-call endpoint with an `answer_url` that points back at its own
`/answer` route, carrying the phone number as a URL-encoded query parameter.

When the callee answers, Vobiz fetches `/answer` and the service returns Vobiz XML.
It greets the caller, then speaks each digit inside its own `<Speak>` element with a
one-second `<Wait>` between them — a single digit in its own tag makes text-to-speech
read the numeral rather than run the digits together into a word, and the pause gives
the caller time to write it down. The whole code is read twice, then a `<Gather>`
offers a repeat: press `1` and `/otp-choice` returns the digits once more.

When the call ends Vobiz posts to `/hangup`, which marks the record delivered and
prunes stale entries. Separately, whenever the user types the code into your site,
your backend posts it to `/verify-otp`, which checks expiry, single use, and the
attempt counter before answering.

```
Your app ──POST /send-otp {"phone":"+15550003333"}──▶ server.py
                                                       │ store.generate() → 6 digits, 5-min TTL
                                                       │ POST api.vobiz.ai …/Call/
                                                       ▼
                                              Vobiz places the call
                                                       │
             callee answers ──▶ POST /answer?phone=%2B15550003333
                                                       │ resolve OTP (CallUUID → phone fallback)
                                                       ▼
                                   <Speak> greeting + "your one-time password is"
                                   <Speak>4</Speak><Wait length="1"/>  … one per digit
                                   <Speak> "I repeat" </Speak> + digits again
                                   <Gather numDigits="1" executionTimeout="8">
                                        ├── 1 ──▶ POST /otp-choice → digits again → <Hangup/>
                                        └── other / timeout ──▶ "Goodbye" → <Hangup/>
                                                       │
                     call ends ──▶ POST /hangup → mark_delivered() + cleanup_expired()

Your app ──POST /verify-otp {"phone","otp"}──▶ {"verified": true|false, "reason": "..."}
```

## Architecture

| File | Responsibility |
|------|----------------|
| `server.py` | FastAPI application. Hosts the app-facing API and the Vobiz webhooks, builds the Vobiz XML, triggers the outbound call, and opens the ngrok tunnel at startup. |
| `otp_store.py` | OTP lifecycle: generation, five-minute expiry, attempt counting, single-use marking, call binding, delivery status, and cleanup. In-memory, keyed by phone number. |
| `.env.example` | Template for local configuration. Copy to `.env`. |
| `requirements.txt` | Pinned runtime dependencies (FastAPI, Uvicorn, Requests, python-dotenv, pyngrok, Pydantic). |
| `LICENSE` | MIT licence text. |

Key helpers inside `server.py`:

| Function | Responsibility |
|----------|----------------|
| `_trigger_vobiz_call()` | POSTs to `https://api.vobiz.ai/api/v1/Account/{auth_id}/Call/` with `X-Auth-ID` / `X-Auth-Token` headers and a 10-second timeout. |
| `_spell_otp()` | Turns `482916` into one `<Speak>` element per digit separated by `<Wait length="1"/>`. |
| `_normalize_phone()` | Restores the leading `+` that URL decoding turns into a space. |
| `setup_ngrok()` | Opens an ngrok tunnel and returns the HTTPS public URL when `PUBLIC_URL` is not set. |

## Running it

With the server running you should see a startup banner listing the resolved base
URL and every route, followed by the ngrok tunnel URL if one was opened:

```
2026-01-01 12:00:00 [INFO] ngrok tunnel: https://<subdomain>.ngrok-free.app
============================================================
  03 — OTP Verification Call
  Send OTP    : POST https://<subdomain>.ngrok-free.app/send-otp
  Verify OTP  : POST https://<subdomain>.ngrok-free.app/verify-otp
  OTP Status  : GET  https://<subdomain>.ngrok-free.app/otp-status/{phone}
  Answer URL  : https://<subdomain>.ngrok-free.app/answer  (set in Vobiz)
  Hangup URL  : https://<subdomain>.ngrok-free.app/hangup
============================================================
```

Confirm the service is healthy:

```bash
curl http://localhost:8000/health
# {"status":"ok","base_url":"https://<subdomain>.ngrok-free.app","example":"03_otp_call"}
```

Place a real OTP call to your own number. This is the step the server exists for —
there is no separate call-placing script; `/send-otp` generates the code and fires
the outbound call in one request:

```bash
curl -X POST http://localhost:8000/send-otp \
  -H "Content-Type: application/json" \
  -d '{"phone": "+15550003333"}'
```

```json
{
  "status": "call_initiated",
  "phone": "+15550003333",
  "call_uuid": "5a9fcfee-3d4c-11ef-bef9-0242ac110005",
  "expires_in_seconds": 300,
  "max_attempts": 3
}
```

Your phone rings. Answer it and you hear the greeting, then the six digits one at a
time with a pause between each, then the same code repeated, then the offer to press
`1` to hear it again. The server log shows the generated code, the call trigger, the
`/answer` hit, and finally the hangup.

Check delivery status at any time:

```bash
curl "http://localhost:8000/otp-status/+15550003333"
```

Then verify the code you heard, exactly as your own backend would:

```bash
curl -X POST http://localhost:8000/verify-otp \
  -H "Content-Type: application/json" \
  -d '{"phone": "+15550003333", "otp": "482916"}'
# {"verified":true,"reason":"verified"}
```

If you would rather place the call yourself instead of going through `/send-otp`,
the underlying Vobiz request is a plain HTTP POST — this is exactly what
`_trigger_vobiz_call()` sends:

```bash
curl -X POST "https://api.vobiz.ai/api/v1/Account/$VOBIZ_AUTH_ID/Call/" \
  -H "X-Auth-ID: $VOBIZ_AUTH_ID" \
  -H "X-Auth-Token: $VOBIZ_AUTH_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "from": "+15550001111",
        "to": "+15550003333",
        "answer_url": "https://<your-public-url>/answer?phone=%2B15550003333",
        "answer_method": "POST",
        "hangup_url": "https://<your-public-url>/hangup",
        "hangup_method": "POST"
      }'
```

Note the `%2B` — the `+` must be percent-encoded in the query string, or it arrives
at `/answer` as a space. See [Make an outbound call](https://www.vobiz.ai/docs/api-reference)
in the API reference for the full request and response shape.

## API and XML reference

### HTTP endpoints

| Method | Path | Called by | Description |
|--------|------|-----------|-------------|
| `POST` | `/send-otp` | Your application | Body `{"phone": "+15550003333"}`. Generates a code and triggers the outbound call. Returns `call_initiated` with `call_uuid`, `expires_in_seconds`, and `max_attempts`. Returns `502` if the call could not be placed. |
| `POST` | `/verify-otp` | Your application | Body `{"phone": "...", "otp": "..."}`. Returns `{"verified": bool, "reason": str}`. |
| `GET` | `/otp-status/{phone}` | Your application | Returns status, expiry timestamp, attempts used, attempts remaining, and the bound call identifier. |
| `POST` | `/answer` | Vobiz | Answer webhook. Reads `CallUUID` from the form body and `phone` from the query string, then returns the Vobiz XML that speaks the code. |
| `POST` | `/otp-choice` | Vobiz | Gather action. Reads `Digits` from the form body and `call_uuid` from the query string. `1` repeats the code; anything else ends the call. |
| `POST` | `/hangup` | Vobiz | Hangup webhook. Marks the record delivered, prunes expired records, returns `OK`. |
| `GET` | `/health` | You | Liveness check; echoes the resolved `base_url`. |

Verification reasons returned by `/verify-otp`: `verified`, `not_found`, `expired`,
`already_used`, `max_attempts`, and `invalid — N attempt(s) remaining`.

Delivery statuses returned by `/otp-status/{phone}`: `not_found`, `pending`,
`calling`, `delivered`, `failed`, `expired`, `used`.

### Vobiz XML elements used

| Element | Attributes used here | Purpose |
|---------|----------------------|---------|
| `<Response>` | — | Root element of every XML document returned to Vobiz. |
| `<Speak>` | `voice="WOMAN"`, `language="en-US"` | Greeting, the "I repeat" line, each individual digit, and the closing message. |
| `<Wait>` | `length="1"` | One-second pause between digits so the caller can write them down. |
| `<Gather>` | `action`, `method="POST"`, `inputType="dtmf"`, `numDigits="1"`, `executionTimeout="8"` | Collects a single DTMF digit for the "press 1 to repeat" option. The nested `<Speak>` is the prompt. |
| `<Hangup>` | — | Ends the call. |

Digit spacing is produced by `_spell_otp()`: the code `482916` becomes six separate
`<Speak>` elements, each holding one digit, each followed by `<Wait length="1"/>`.
Isolating a digit in its own element keeps text-to-speech from reading the sequence
as a single number or word.

Full element documentation lives in the [Vobiz XML reference](https://www.vobiz.ai/docs).
