# Eduventure investor briefing

One self-contained page. No build step, no dependencies.

The briefing content is **AES-256-GCM encrypted** inside `index.html` and decrypted
in the browser only when the correct PIN is entered. The deck PIN is not stored in
this repository and is not recoverable from these files.

## Publish on GitHub Pages

1. Upload these files to the repository root.
2. Settings → Pages → **Source: Deploy from a branch** → `main`, folder `/ (root)`.
3. The site appears at `https://<user>.github.io/<repo>/` within a minute.

## Per-investor links

Append `?v=<code>` to the URL. The code is shown against that viewer in the
analytics, and is remembered in their browser for later visits.

    https://<user>.github.io/<repo>/?v=sequoia
    https://<user>.github.io/<repo>/?v=accel

Without a code a viewer appears as "Visitor 1", "Visitor 2", and so on.

## Analytics

Open `#analytics` on the live page, or use the "Page analytics" link in the bottom
bar, then enter the analytics PIN.

Visit data is written to Supabase. `index.html` carries the project URL and the
**publishable** key, which is designed to be public: the `ev_events` table grants
`anon` INSERT only and has no SELECT policy, so that key cannot read back who
viewed the deck. Reading goes through `ev_stats(pin)`, a SECURITY DEFINER function
gated on a PIN held in a table `anon` cannot touch.

Recorded per viewer: number of views, total time, time per section, furthest
section reached, device, first and last visit.

## Things to know

- **Pages sites are public.** On GitHub Free and Pro a Pages site is reachable by
  anyone with the URL even when the repository is private. The PIN, not the repo
  setting, is what keeps the briefing closed.
- `robots.txt` and the `noindex` meta tag are requests, not enforcement.
- Changing the deck PIN means re-encrypting the content; it cannot be edited in place.
- Fonts load from Google Fonts, which exposes a visitor's IP to Google. To avoid
  that, self-host the three families and drop the `fonts.googleapis.com` link.
- Visitors are counted per browser. The same person on laptop and phone is two rows
  unless both were opened from the same `?v=` link.
