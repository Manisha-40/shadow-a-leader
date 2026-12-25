# Shadow a Leader

Two separate static websites. No build step.

- `students/`: student website, Vercel project `shadow-a-leader`
- `leaders/`: leader website, Vercel project `shadow-a-leader-cxo`

Each folder has its own page, styles, fonts and images, so a shared change (such as the logo) must be made in both. Push to `main` and Vercel redeploys both sites.

Both pages carry a `noindex` tag: remove it from each `index.html` once photo, quote and logo permissions are in place.

ISB's headline font, Reckless, is licensed. Ask ISB's brand team for the web font, then follow the note at the top of each `style.css`.
