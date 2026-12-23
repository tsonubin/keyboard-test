# Keycheck

A free, static online keyboard tester for identifying intermittent keys, missed presses and repeat gaps.

[Open Keycheck](https://keyboard-test.tsonubin.com/)

- Live key map, keydown and keyup tracking, repeat-rate measurement, and 3-second hold tests.
- Mac and PC ANSI, ISO and JIS physical layouts; international key legends and browser-layout detection where supported.
- English, Simplified Chinese, Traditional Chinese, Japanese, Korean, Spanish, French and German UI.

Keys are processed locally by the browser. No account, backend, analytics, or installation is needed. Timing depends on the operating system and browser; flagged gaps are a reason to retest a key.

## Run locally

Open `site/index.html` in your browser. No dependencies or build step.

## Deploy

The site is hosted on Cloudflare Workers Static Assets. It contains no Worker script.

```sh
wrangler deploy
```
