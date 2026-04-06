# wit

`wit` automates WhatsApp Web through Firefox using one saved browser profile per WhatsApp account.

This is the personal-account path, not the WhatsApp Business API. Login is done in a normal visible Firefox window, then later sends can reuse the same cached session in visible or headless mode.

## Requirements

- Python 3.12+
- Firefox
- `geckodriver`
- `selenium`
- Termux:X11 for visible login on Android/Termux

Install the Python dependency:

```bash
pip install -r requirements.txt
```

## Usage

First login:

```bash
./wit auth mywa
```

Send to a saved chat name:

```bash
./wit mywa --send "hello" --to "Alice"
```

Send to a phone number:

```bash
./wit mywa --send "hello" --to "+15551234567"
```

Reuse the cached session headlessly:

```bash
./wit mywa --send "hello" --to "+15551234567" --headless
```

Fetch unread messages as JSON:

```bash
./wit fetch mywa
./wit fetch mywa --headless
```

Inspect, rename, or remove cached profiles:

```bash
./wit mywa
./wit list
./wit nickname mywa personal
./wit logout personal
```

## Notes

- Cached Firefox session data is stored under `.wprofiles/<profile>/firefox`.
- Headless mode only works after a visible login has already been cached.
- If `DISPLAY` is missing, `wit` tries to start Termux:X11 automatically.
- Chat-name targeting depends on current WhatsApp Web selectors and is less stable than direct phone-number targeting.
- Fetching unread messages opens those chats and will typically mark them as read.
