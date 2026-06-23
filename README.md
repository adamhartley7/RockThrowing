# 🪨 Rock vs Rock — can you hit a flying rock with another rock?

An **interactive visual explainer**, set on a sunny riverside, about one
deceptively deep question:

> A friend lobs a rock across the river. Before it lands, you throw a *second*
> rock to smack the first one out of the air — mid-flight, mid-river.
> How hard is that, how does it differ between people, and how many throws
> would it really take?

It's a single self-contained `index.html` — no build step, no dependencies,
no tracking. Open it in any modern browser, or publish it straight to GitHub
Pages.

👉 **[Open `index.html`](index.html)**

---

## What's inside

| Section | What you can do |
| --- | --- |
| **The Problem** | Why intercepting an already-thrown, falling target is five hard things at once. |
| **Throw Lab** 🎯 | *The centerpiece.* Set your speed, angle and release timing and throw the second rock yourself. Watch the trajectories, the closest pass, and the splash. Hit **“Show me the solution”** to see the ideal interception. |
| **Anatomy of a Miss** | Drag the three sources of human error — speed, angle, timing — and watch the spray of outcomes widen around the bullseye. |
| **Three Throwers** | Three twenty-year-old men. Same age, same sex — still different humans. Run a Monte-Carlo and see each person's *throws-to-first-hit* distribution. |
| **Five Throwers** | A 10-year-old boy and a 20-year-old woman join. See how the throwing-speed gap reshapes the expected number of throws — with honest caveats about averages vs. individuals. |
| **Boost Your Aim** | Toggle real techniques (practice, aim-for-the-apex, optimal rock mass, slow-and-aim, spotter feedback) and watch hit-rate, expected throws, and an efficacy leaderboard update live. The best method depends on *who* is throwing. |
| **The Statistics** | The geometric distribution: `E[throws] = 1 / p`, “90% certain by”, and the volley shortcut for groups. |

Everything is driven by **real projectile physics** (constant gravity, a genuine
interception solver) and a small Monte-Carlo engine that runs in your browser.

## How the model works (grounded but playful)

- **Physics.** 2-D projectile motion at `g = 9.81 m/s²`. The first rock is a
  fixed lob; for the second, an interception solver searches flight times and
  picks the most apex-forgiving launch each thrower can actually reach.
- **People.** Each thrower has a mean throwing speed and a spread (standard
  deviation) in speed, launch angle and release timing. A hit is a
  *probability per throw*, estimated by simulating thousands of throws.
- **The throwing-speed gap.** Overarm throwing velocity shows one of the
  largest sex differences of any motor task; children throw slower and more
  variably as coordination develops. Here the weaker throwers sit right at the
  edge of the speed they need — which is why raw-speed tricks help them far
  more than they help strong throwers, and why “slow down & aim” can even
  *backfire* for them. Accuracy (aim) is modelled as broadly similar across
  adults.
- **Throws to hit.** Number of throws until the first hit is **geometric**:
  average `1/p`, and `P(hit by k) = 1 − (1 − p)ᵏ`. A group volley combines as
  `1 − Π(1 − pᵢ)`.

These are reasonable approximations for intuition, **not** a biomechanics-grade
simulator: the hit ring is enlarged for playability, air drag and spin are
ignored, and the human numbers describe illustrative archetypes, not real
individuals. Every constant lives at the top of the `<script>` block in
`index.html` — tweak away.

## Run it locally

No tooling required:

```bash
# just open the file…
open index.html        # macOS
xdg-open index.html    # Linux
# …or serve it
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Publish to GitHub Pages

1. Push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick your
   branch and the **`/ (root)`** folder, and **Save**.
4. Your explainer goes live at `https://<you>.github.io/<repo>/` within a minute
   or two. (The included `.nojekyll` file tells Pages to serve the static file
   as-is.)

## Accessibility & performance

- Fully responsive, mobile-friendly, no horizontal scroll.
- Honors `prefers-reduced-motion` for visitors who turn animations down.
- Pure vanilla JavaScript and Canvas — no frameworks, no network calls.

## License

[MIT](LICENSE) — do whatever you like; a credit is appreciated. 🌊☀️🪨
