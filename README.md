# econ1626-ai-future-forecast

**The Office Above the Site** — an interactive, evidence-based forecast of how AI will reshape the Australian construction economy between 2027 and 2030.

🔗 **Live site:** `https://YOUR-USERNAME.github.io/econ1626-ai-future-forecast/forecast.html`
*(update this link once GitHub Pages is enabled — see below)*

## The thesis

Australian construction is the industry *least* likely to be automated by AI, yet the one with the most to lose from getting AI wrong. Robots won't take the tools — the algorithm takes the clipboard. Between 2027 and 2030, AI will leave physical trades almost untouched while compressing the information work stacked in "the office above the site": estimating, quoting, design coordination, compliance and scheduling. The result is **distributional, not apocalyptic** — the central question is *who captures the productivity dividend*, not how many jobs vanish.

## How to navigate the essay

The single-page essay (`forecast.html`) is structured in five parts:

1. **The Claim** — the thesis and the headline statistics that frame it.
2. **Capabilities → Economic Channels** — how each AI capability transmits through a mechanism to a measurable economic outcome (productivity, tasks/employment, industry structure, wages/distribution).
3. **Three Futures** — an **interactive scenario simulator** (baseline / upside / downside). Drag the adoption, SME-access and reskilling sliders to watch the mechanism move across four live readouts and a trajectory chart.
4. **The Policy Playbook** — three concrete policy levers, sequencing, trade-offs, the key unintended consequence, and KPIs to track.
5. **Methods, Data & Uncertainty** — the model logic, AI-tooling disclosure, and an honest account of what could break the forecast.

## Repository contents

| File | Purpose |
|---|---|
| `forecast.html` | The complete interactive web essay (self-contained: HTML + CSS + JS). |
| `README.md` | This file. |

The essay is intentionally a single file for portability and reproducibility — the only external dependencies are Google Fonts and the Chart.js CDN, both loaded over HTTPS. If the Chart.js CDN is unavailable, the page degrades gracefully (the simulator readouts still work; only the trajectory chart is replaced with a notice).

## The interactive model

The scenario simulator is a **transparent heuristic, not an econometric prediction**. It maps three input levers to four outputs through documented relationships calibrated to the cited evidence (RBA exposure figures, McKinsey productivity data, JSA augmentation modelling, PwC wage data). Full assumptions are documented in §05 of the essay. The goal is to make the *mechanism legible and falsifiable*, not to claim false precision.

## Running locally

No build step. Either:

```bash
# Option 1: just open it
open forecast.html

# Option 2: serve it (recommended, avoids any file:// quirks)
python3 -m http.server 8000
# then visit http://localhost:8000/forecast.html
```

## Enabling GitHub Pages

1. Push this repo to GitHub.
2. Repo **Settings** → **Pages**.
3. Under "Build and deployment", set **Source** to *Deploy from a branch*, branch **main**, folder **/ (root)**.
4. Save. After a minute the site is live at `https://YOUR-USERNAME.github.io/econ1626-ai-future-forecast/forecast.html`.

## AI-tooling disclosure

This project was researched and built with AI assistance (Claude, Anthropic): structuring the argument, synthesising live web research into current Australian sources, drafting and refining prose, and writing the HTML/CSS/JavaScript. The thesis, framing, scenario logic and the family-renovation-business vantage point are the author's own. Every statistic links to its primary source.

## Author

Alexander Rutkowski — ECON1626, RMIT, Semester 1 2026
