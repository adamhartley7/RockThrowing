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
   left/right scatter) that shrink the hit window to a few centimetres.
3. **Five throwers** — three 20-year-old men (already very different from each
   other → *genetic variability inside one group*), then a 10-year-old boy and a
   20-year-old woman join. Re-roll everyone's genetics to draw a fresh population.
4. **So… how many throws?** — each throw is a coin-flip with tiny probability *p*,
   so "throws until first hit" follows a **geometric distribution**. Live table of
   *p*, expected throws (1/*p*), and the throws needed for 50% / 95% confidence,
   plus a probability-vs-throws chart.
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
  math turns that into expected throws and confidence horizons.

The demographic numbers (arm speed, aim/timing variability by age and sex) are
grounded approximations chosen for intuition and clarity — **population averages,
not individual destiny.** This is a teaching toy, not a biomechanics-grade
simulator. Everything is computed live in your browser; the whole engine is inlined
at the bottom of `index.html`, ready to be tinkered with.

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

An empty `.nojekyll` file is included so Pages serves the static file as-is.

## License

MIT — see [`LICENSE`](LICENSE). Have fun by the river. 🏊
