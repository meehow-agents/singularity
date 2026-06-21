# Singularity

A landing page for a fictional startup. **Singularity** is the moment your
scattered thinking converges — a calm, personal AI workspace where your notes,
ideas, and references collapse into one place that thinks with you.

## Preview

It's a single static file with no build step. Either:

- Open `index.html` directly in a browser, or
- Serve the folder: `python3 -m http.server` then visit `http://localhost:8000`

A network connection lets the page load its webfonts (Fraunces + Inter); offline
it falls back to system serif/sans and still looks right.

## What's inside

One file, `index.html` — semantic HTML, embedded CSS, and a few lines of vanilla
JS. No framework.

- **Hero** — a confident serif headline, one CTA, and a convergence visual
  (concentric orbits collapsing to a glowing point) built entirely in CSS.
- **Value section** — three points separated by hairline dividers.
- **Closing panel** — a dark, gradient-lit call to action.
- **Footer** — wordmark, links, and a quiet sign-off.

## Design notes

- Warm off-white base, near-black ink, a single cosmic-violet accent. No pure
  black or white.
- Fraunces (warm serif) for headlines, Inter for everything else.
- Considered details: SVG grain overlay, a soft gradient glow, hairline rules,
  rounded corners, one hover lift on the buttons, and a gentle fade-in on scroll.
- Accessible: semantic landmarks, a skip link, visible focus states, an
  `aria-label`'d hero visual, graceful no-JS degradation, and full
  `prefers-reduced-motion` handling (orbits and fades stop).
- Responsive from ~360px up.
