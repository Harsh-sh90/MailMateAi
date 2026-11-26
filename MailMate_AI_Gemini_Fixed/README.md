# MailMate AI — Gemini Edition (Fixed)

A Streamlit email assistant powered by Google Gemini.

## Features
- Email category classification
- High / Medium / Low priority estimation
- Short email summary
- Key points extraction
- Editable suggested reply
- Download reply as TXT
- Local SQLite history and CSV export

## Run on macOS
1. Extract this ZIP.
2. Open the folder in VS Code.
3. Open `.env` and add your Google AI Studio key:
   `GEMINI_API_KEY=your_new_key_here`
4. Keep your working model setting, e.g. `GEMINI_MODEL=gemini-3.5-flash`.
5. In Terminal, run:
   `chmod +x run_mac.command`
   `./run_mac.command`

If `.env` is missing, the script creates it from `.env.example` and opens it for editing.
After adding the key, run `./run_mac.command` again.

## Important fix
Every successful analysis gets a unique reply-editor widget key. This prevents Streamlit
from showing the previous email's edited reply when a new email is analysed.

## Privacy and limitations
Email content is sent to Google Gemini for analysis and stored locally in `email_history.db`.
Use sample or non-confidential emails unless you have permission. This demo does not connect
to Gmail, monitor an inbox, or send messages automatically.

## Troubleshooting
- `401` / invalid key: check the key in `.env`.
- `404` model not found: set `GEMINI_MODEL` to a model enabled for your AI Studio key.
- `429`: free-tier rate limit/quota reached; wait or check AI Studio usage.
- `503`: Gemini is temporarily unavailable; wait and retry.
- If a prior reply is still visible after replacing files, stop Streamlit with Ctrl+C and
  restart it using `./run_mac.command`.
