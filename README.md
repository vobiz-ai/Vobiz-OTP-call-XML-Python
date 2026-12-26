# Voice OTP calls with VobizXML and Python

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB.svg)](https://www.python.org/)
[![Vobiz docs](https://img.shields.io/badge/Vobiz-docs-E83C00.svg)](https://www.vobiz.ai/docs/examples/vobiz-otp-call-xml-python)

Verify users by phone call: your app asks for a one-time code, the server calls the user and reads it digit by digit, then checks the code they type.

**Built with:** Python, the Vobiz Call API, VobizXML `<Speak>`, `<Gather>`, `<Redirect>` and `<Hangup>`, FastAPI

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/how-it-works-dark.svg">
  <img src="./assets/how-it-works-light.svg" alt="Your app asks the server for an OTP call; the server creates a code, places the call through the Vobiz API, and the call reads the code digit by digit.">
</picture>

1. `POST /send-otp` creates a six-digit code with a 5-minute lifetime and asks the Vobiz API to place the call.
2. Vobiz calls the person.
3. The phone network rings the phone.
4. Vobiz fetches `/answer`, which reads the code one digit at a time. Pressing 1 hears it again. Your app then checks the code the person typed with `POST /verify-otp`.

## Before you start

- Python 3.10 or newer.
- A Vobiz account with a phone number (DID).
- Your Vobiz Auth ID and Auth Token, to place calls.
- A public HTTPS URL for your server. Locally, the app opens an [ngrok](https://ngrok.com) tunnel for you; in production, set `PUBLIC_URL`.

## Run it

### 1. Clone the repo

```bash
git clone https://github.com/vobiz-ai/Vobiz-OTP-call-XML-Python.git
cd Vobiz-OTP-call-XML-Python
```

### 2. Install the dependencies

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 3. Configure

```bash
cp .env.example .env
```

Fill in `.env` with the variables under [Configuration](#configuration). Leave `PUBLIC_URL` empty to use ngrok locally.

### 4. Start the server

```bash
python server.py
```

The banner prints the server's public URL, including the **Answer URL** and **Hangup URL**.

### 5. Send an OTP

```bash
curl -X POST http://localhost:8000/send-otp \
  -H 'Content-Type: application/json' \
  -d '{"phone": "+91XXXXXXXXXX"}'
```

The server places the call itself: there's no application to set up.

### 6. Test it

Answer the call: you hear the code one digit at a time, and pressing `1` repeats it. Then check it:

```bash
curl -X POST http://localhost:8000/verify-otp \
  -H 'Content-Type: application/json' \
  -d '{"phone": "+91XXXXXXXXXX", "otp": "123456"}'
```

The right code returns `200` with `{"valid": true}`; a wrong one returns `400`.

## Configuration

| Variable | Required | Default | Description |
|---|---|---|---|
| `VOBIZ_AUTH_ID` | Yes | None | Your Vobiz Auth ID, sent as `X-Auth-ID` to place calls. |
| `VOBIZ_AUTH_TOKEN` | Yes | None | Your Vobiz Auth Token, sent as `X-Auth-Token`. Keep it out of version control. |
| `FROM_NUMBER` | Yes | Empty | Your Vobiz number: the caller ID the user sees. |
| `HTTP_PORT` | No | `8000` | Port the server listens on, and the port ngrok tunnels to. |
| `PUBLIC_URL` | No | Empty | Your server's public HTTPS URL. When set, ngrok is skipped and every callback URL is built from it. |
| `NGROK_AUTH_TOKEN` | No | Empty | ngrok auth token for local development. Without it, ngrok opens a short-lived anonymous tunnel. |

## Endpoints

Vobiz calls `/answer`, `/otp-choice` and `/hangup`. Your app uses these:

| Method | Path | Description |
|---|---|---|
| POST | `/send-otp` | Create a code and place the call. |
| POST | `/verify-otp` | Check the code the user entered. |
| GET | `/otp-status/{phone}` | Whether the code was delivered. |
| GET | `/health` | Health check. |

## Troubleshooting

| Problem | Likely cause | Fix |
|---------|--------------|-----|
| `/send-otp` returns `502 Failed to trigger call` | `VOBIZ_AUTH_ID` / `VOBIZ_AUTH_TOKEN` empty or wrong, `FROM_NUMBER` not a DID on the account, or the 10-second request timeout in `_trigger_vobiz_call()` elapsed. | Check the values in `.env`, confirm the DID belongs to your account, and read the exception text in the `Failed to trigger call` log line — it carries the upstream error. |
| The call connects but says "we could not retrieve your one-time password" | `/answer` could not resolve a record. The create-call response returns `api_id` and `request_uuid`, neither of which equals the `CallUUID` Vobiz posts to `/answer`, so resolution falls through to the `phone` query parameter — and that record has already expired, or the parameter was lost. | Make sure `answer_url` still carries `?phone=%2B...`, and answer the call within the five-minute `OTP_EXPIRY_MINS` window. |
| Phone number arrives at `/answer` with a leading space instead of `+` | `+` in a query string decodes to a space. | `_normalize_phone()` repairs this automatically. When constructing the URL yourself, percent-encode the `+` as `%2B`. |
| `/verify-otp` returns `not_found` for a code the user definitely heard | `OTPStore` is a plain in-process dictionary. Restarting the server, or running more than one worker process, loses or splits the records. | Keep the single-process `python server.py` entry point for testing; move to a shared store before running multiple workers. |
| `/verify-otp` returns `expired` or `max_attempts` | The code is older than `OTP_EXPIRY_MINS` (5), or three attempts have already been counted for it. Note that every attempt increments the counter, including wrong ones. | Call `/send-otp` again to issue a fresh code. Adjust the constants in `otp_store.py` if your flow needs a different window. |
| Server starts but Vobiz never reaches the webhooks | `BASE_URL` is captured once at startup. If the ngrok tunnel restarted, the URL baked into `answer_url` is stale. | Restart `server.py` after the tunnel changes, or set `PUBLIC_URL` to a stable HTTPS address. |
| ngrok fails to start or the tunnel drops repeatedly | No `NGROK_AUTH_TOKEN`, or an existing agent session is already running. | Set `NGROK_AUTH_TOKEN` in `.env`, close other ngrok sessions, or set `PUBLIC_URL` and bypass ngrok entirely. |
| Caller presses `1` but the code is not repeated | `/otp-choice` resolves the record by the `call_uuid` query parameter alone; if the value bound at call time does not match, no code is found and the call ends politely. | Confirm the `Digits` field is arriving in the form body. |

## Before you go to production

A voice OTP is an authentication factor. Treat this service as part of your auth
surface, not as a demo endpoint.

- **The generated code is logged.** `server.py` writes `OTP generated for {phone}:
  {otp}` at `INFO`. That is deliberate for local testing and unacceptable anywhere
  else — remove or redact that log line before deploying, and check that your log
  shipper is not retaining it.
- **Protect `/send-otp`.** As written it is unauthenticated and every request places
  a billable outbound call. Put your own authentication in front of it, and never
  expose it directly to the public internet.
- **Rate limit before you ship.** There is no throttling in this example. Cap
  requests per phone number, per account, and per source IP, add a cooldown between
  consecutive codes to the same number, and reject a phone number that has already
  been called several times within a short window.
- **Guard against toll fraud.** Outbound voice is chargeable, which makes an open
  OTP endpoint an attractive target for pumping traffic towards expensive
  destinations. Allowlist the country codes you actually serve, set a per-account
  daily call cap, and alert on unusual volume or on a spike of unanswered calls.
- **Keep the expiry and attempt limits short.** The five-minute TTL, single-use flag,
  and three-attempt cap in `otp_store.py` exist to bound a brute-force window. Do
  not widen them casually; six digits with unlimited attempts is not a secret.
- **Do not return the code.** No endpoint here echoes the OTP back over HTTP, and
  `/otp-status` deliberately returns delivery metadata only. Keep it that way.
- **Webhooks are unauthenticated.** `/answer`, `/otp-choice`, and `/hangup` accept
  any POST. Serve them over HTTPS on an unguessable path, restrict them to Vobiz
  source addresses where you can, and treat everything in the form body as
  untrusted input.
- **Keep credentials out of the repository.** `.env` is already in `.gitignore`.
  Use your platform's secret manager in a deployed environment rather than a file
  on disk, and rotate the auth token if it is ever printed or shared.
- **Phone numbers are personal data.** They are stored in memory here and appear in
  logs. Apply your own retention and access rules before that reaches production.

## Learn more

- [Docs page for this example](https://www.vobiz.ai/docs/examples/vobiz-otp-call-xml-python)
- [Reference](./REFERENCE.md): the full call flow, file layout, endpoints and customization notes
- [Appointment reminder calls with VobizXML](https://github.com/vobiz-ai/-Vobiz-Appointment-reminder-XML-Python): another outbound call, with a key press to confirm.
- [Keypad phone number capture with VobizXML](https://github.com/vobiz-ai/Vobiz-Number-Capture-XML-Python): collect a number from the caller's keypad.
- [Make an outbound call](https://www.vobiz.ai/docs/call/make-call): the Call API the server uses.
- [Speak XML element: read text aloud on a call](https://www.vobiz.ai/docs/xml/speak): every `<Speak>` attribute.

## Support

- **A problem with this example:** [open an issue](https://github.com/vobiz-ai/Vobiz-OTP-call-XML-Python/issues).
- **Your account, your numbers or a live call:** in the [Vobiz Console](https://console.vobiz.ai), click **Support** > **Submit a Ticket**. Include the call UUID and the time of the call. Never share your Auth Token.
- **Platform status:** [status.vobiz.ai](https://status.vobiz.ai)

## License

[MIT](./LICENSE) © Vobiz

**Maintainer:** Piyush Sahoo · [LinkedIn](https://www.linkedin.com/in/piyush-s713/)
