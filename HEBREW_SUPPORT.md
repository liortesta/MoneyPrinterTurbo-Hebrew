# Hebrew Support (עברית)

![Hebrew WebUI screenshot](docs/webui-hebrew.png)

This is a fork of [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo)
with added Hebrew language support. All credit for the core application goes to the
upstream project and its contributors (see `LICENSE`).

## What this fork adds

1. **Hebrew WebUI** — a full Hebrew translation at `webui/i18n/he.json`.
   Set it as the default by adding `language = "he"` under `[ui]` in your `config.toml`,
   or pick it from the language selector in the top-right of the WebUI.

2. **RTL subtitle fix (BiDi)** — burned-in Hebrew/Arabic subtitles were rendered in
   logical order, which made them appear reversed on screen. `app/services/video.py`
   now reorders each wrapped subtitle line with the BiDi algorithm so right-to-left
   text displays correctly.

## Setup notes for Hebrew

- Install the extra dependency used for right-to-left text:
  ```
  pip install python-bidi
  ```
- Add a **Hebrew-capable font** to `resource/fonts/` (e.g. an OFL-licensed font such as
  *Noto Sans Hebrew*, or any `.ttf` that contains Hebrew glyphs) and select it as the
  subtitle font. A proprietary font is intentionally **not** bundled here for licensing
  reasons.
- For Hebrew voiceover, the free `edge-tts` provider includes the voices
  `he-IL-HilaNeural` (female) and `he-IL-AvriNeural` (male).

Everything else works exactly like upstream — see `README.md` / `README-en.md`.
