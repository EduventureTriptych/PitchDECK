# Eduventure investor briefing

A single self-contained page. Open `index.html` — no build step, no dependencies.

The briefing content is **AES-256-GCM encrypted** inside `index.html`. It is
decrypted in the browser only when the correct PIN is entered. The PIN is not
stored in this repository and is not recoverable from these files.

## Publish on GitHub Pages

1. Create a repository and upload these files to the repository root.
2. Settings → Pages → **Source: Deploy from a branch** → branch `main`, folder `/ (root)`.
3. Wait ~1 minute. The site appears at `https://<user>.github.io/<repo>/`.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole briefing: lock screen, encrypted deck, styles, scripts. |
| `robots.txt` | Asks crawlers to stay away. |
| `.nojekyll` | Tells Pages to serve files as-is. |

## Things to know

- **Pages sites are public.** On GitHub Free and Pro, a Pages site is reachable by
  anyone with the URL even when the repository is private. The PIN, not the repo
  setting, is what keeps the briefing closed.
- `robots.txt` and the `noindex` meta tag are requests, not enforcement. Treat the
  URL itself as semi-public and share it only with people you'd give the PIN.
- Changing the PIN means re-encrypting the content; it cannot be edited in place.
- Fonts load from Google Fonts, which exposes a visitor's IP to Google. To avoid
  that, self-host the three font families and drop the `fonts.googleapis.com` link.
- There is **no visit tracking**. The analytics dashboard from the Claude version
  depended on Claude's database and sign-in, neither of which exists here.
