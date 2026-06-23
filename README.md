# 🪨 Rock, Meet Rock

**An interactive, riverside-themed explainer on the absurd difficulty of hitting a
thrown rock in mid-air — with a second thrown rock.**

One stone is already arcing over the river. A beat later you fling a second one,
trying to catch it in the air. This little web toy lets you *feel* how hard that
is, then quantifies it: real projectile physics, a real interception (lead)
solver, and a live Monte-Carlo statistics engine — all wrapped in a sunny day by
the water.

👉 **[Open `index.html`](index.html)** in any browser. No build, no server, no
dependencies. Double-click it and play.

---

## What's inside

The page walks through one idea at a time:

1. **The throw, live** — a hands-on lab. *You aim* Rock&nbsp;#2 with power / angle /
   release-timing sliders (a dashed preview shows both arcs and where Rock&nbsp;#1 will
   be the instant you let go), or switch to *Watch a thrower* and let one of the
   cast fire with their own natural wobble — auto-throw to watch the hits trickle in.
2. **Why it's hard** — the four independent error sources (power, aim, timing,
   left/right scatter) that shrink the hit window to a few centimetres — then an
   **"anatomy of a miss" scatter**: pick a thrower and watch 600 real throws land
   as a cloud of dots around the tiny capture disc. The cloud's *shape* shows
   which gremlin dominates (wide = loose timing, tall = scattered aim).
3. **Five throwers** — three 20-year-old men (already very different from each
   other → *genetic variability inside one group*), then a 10-year-old boy and a
   20-year-old woman join. Re-roll everyone's genetics to draw a fresh population.
4. **So… how many throws?** — each throw is a coin-flip with tiny probability *p*,
   so "throws until first hit" follows a **geometric distribution**. Live table of
   *p*, expected throws (1/*p*), and the throws needed for 50% / 95% confidence, a
   probability-vs-throws chart, and a **throws-to-hit histogram** whose mean and
   median markers sit apart — a visceral lesson in why a skewed "average" misleads.
5. **How to need fewer throws** — toggle accuracy methods (deliberate practice, a
   spotter calling the lead, matched rocks, computing the lead, striking at the
   apex, technique coaching) and watch the predicted throws collapse. A leaderboard
   ranks each method's efficacy *for the selected person* — because the best fix
   depends on whose error is loudest.
6. **Many hands** — coordinated volleys: the team's per-round hit chance is
   `1 − ∏(1 − pᵢ)`, with sharply diminishing returns as more arms join.

## The model (grounded but playful)

- **Physics:** 2-D projectile motion, `g = 9.81 m/s²`. Rock&nbsp;#1 is lobbed across
  the river; Rock&nbsp;#2 is launched from the mats.
- **Interception:** given a thrower's arm speed and reaction delay, the engine
  solves for the launch angle and time that place Rock&nbsp;#2 at Rock&nbsp;#1's *future*
  position (numeric root-find on a single lead equation). If a thrower's arm is too
  weak to reach the arc at all, that's reported — and it matters.
- **Per-throw error:** every throw samples release-speed, aim-angle, release-timing
  and out-of-plane scatter from the thrower's distributions; a "hit" is a closest
  approach within the capture radius (a slider — loosen it to be kind, tighten it
  for the true challenge).
- **Statistics:** thousands of simulated throws estimate *p*; geometric-distribution
  math turns that into expected throws and confidence horizons. The heavy
  Monte-Carlo runs in a **Web Worker** (built at runtime from the inlined engine, so
  it's the same code — with a synchronous fallback if Workers are unavailable), so
  the page never janks while it recomputes.

The demographic numbers (arm speed, aim/timing variability by age and sex) are
grounded approximations chosen for intuition and clarity — **population averages,
not individual destiny.** They're anchored to throwing sports-science: untrained
adults throw roughly 20–29 m/s (men) and 13–20 m/s (women); the overarm "throwing
gap" is mostly body size rather than technique (van den Tillaar 2019; PMC5313487);
and accurate-release timing windows collapse to milliseconds as distance grows
(Calvin 1983; Hore et al. 1996). This is a teaching toy, not a biomechanics-grade
simulator. Everything is computed live in your browser; the whole engine is inlined
at the bottom of `index.html`, ready to be tinkered with.

## Accessibility

Built to be usable by everyone: honours `prefers-reduced-motion` (the animated
river freezes to a single static frame and the hero stops auto-throwing — a
throw you trigger still animates), full keyboard operation with a visible
high-contrast focus ring, `aria-pressed` toggles and `aria-valuetext` sliders, a
screen-reader live region mirroring the arena's hit tally, a skip link, decorative
emoji hidden from assistive tech, and WCAG-AA text contrast throughout.

## Run it locally

```bash
# literally just open the file
open index.html      # macOS
xdg-open index.html  # Linux
```

## Publish to GitHub Pages

1. Push this repo to GitHub.
2. **Settings → Pages → Build and deployment → Source: _Deploy from a branch_.**
3. Pick your branch and the **`/ (root)`** folder, then **Save**.
4. Wait a moment and visit `https://<you>.github.io/<repo>/`.

An empty `.nojekyll` file is included so Pages serves the static file as-is. A
1200×630 **`og-image.png`** is included for rich link previews; the social/canonical
`<meta>` tags in `index.html` point at `https://adamhartley7.github.io/rockthrowing/`
— if your Pages URL differs, update those `og:url` / `og:image` / `canonical` values
to match (and regenerate `og-image.png` by screenshotting the hero at 1200×630).

## License

MIT — see [`LICENSE`](LICENSE). Have fun by the river. 🏊
