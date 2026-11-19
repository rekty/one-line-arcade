# One-Line Arcade

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge) [![Made with pollinations.ai](docs/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

Made with [pollinations.ai](https://pollinations.ai/?ref=badge).

Describe the game you dream of, in one line. A Pollinations text model writes a
complete, self-contained browser game — rules, art and sound in one HTML file —
and you play it right in the page, sandboxed.

Live: https://rekty.github.io/one-line-arcade/

## How it works

1. **Sign in with Pollinations.** The page runs Pollinations' device flow
   (`POST https://enter.pollinations.ai/api/device/code`, then polls
   `/api/device/token`). You approve a short code in the browser; the access
   token stays in `sessionStorage` for that tab only and is gone when the tab
   closes. Nothing is pasted, and there is no owner key in the page.
2. **Write.** `POST https://gen.pollinations.ai/v1/chat/completions` with
   `openai/gpt-5.3-codex` (free, `paid_only: false`) and a JSON-reply system
   prompt that pins down what a playable single-file game is.
3. **Check.** The reply is validated against eight rules before anything runs:
   nothing external is loaded, no network calls, no browser storage, a canvas or
   DOM loop, keyboard input, touch controls, a real `<script>`, and a size cap.
   A failed draft is sent back once with the exact rule names to repair. A draft
   that still fails is **rejected**: it is not played and not downloadable, and
   the page says which rules it broke.
4. **Play.** The HTML lands in `<iframe sandbox="allow-scripts allow-pointer-lock">`
   with a `Content-Security-Policy` injected into the document
   (`default-src 'none'; script-src 'unsafe-inline'; style-src 'unsafe-inline'; img-src data:; media-src data:; connect-src 'none'; form-action 'none'`),
   and the iframe carries the same policy through its `csp` attribute. The
   sandbox stops a game from touching this page or navigating the tab; the CSP
   stops it from phoning home even though a sandboxed frame is not same-origin.
   You can download the game and keep it.

Every model call bills **your own** Pollinations balance — the app never holds a
key of its own.

## Models

| Role | Model | Why |
|---|---|---|
| Writes the game | `openai/gpt-5.3-codex` | free (`paid_only: false`) and the best free model here at writing code |
| Fallbacks in the dropdown | `openai/gpt-5.4-mini`, `openai/gpt-5.4-nano` | also free, smaller, faster |

The picker is populated from the same three IDs in `index.html` (`MODELS`), so a
reviewer can see exactly which models the page can call.

## Run it

No build, no dependency:

```bash
python3 -m http.server 8777
# open http://localhost:8777
```

## Files

| Path | What |
|---|---|
| `index.html` | the whole app: UI, device sign-in, prompt, validator, sandboxed player |
| `docs/screenshot.png` | the app with a generated game running |
| `docs/badge-made-with.svg` | the official “Made with pollinations.ai” badge, vendored so the README and the page do not depend on another host |

MIT.
