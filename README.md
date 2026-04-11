# GenderLens — AI Gender Bias Detector

> **Detect gender bias in any text or URL in seconds.**  
> Powered by Google Gemini AI. Free to use. One HTML file.

[![Made by Anvi Karanjkar](https://img.shields.io/badge/Made%20by-Anvi%20Karanjkar-b83820?style=flat-square)](https://www.linkedin.com/in/anvi-karanjkar)
[![Powered by Gemini](https://img.shields.io/badge/Powered%20by-Google%20Gemini-4285F4?style=flat-square&logo=google)](https://aistudio.google.com)
[![Zero dependencies](https://img.shields.io/badge/Dependencies-Zero-success?style=flat-square)](GenderLens.html)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](LICENSE)

---

## What it does

GenderLens analyses any text or webpage for gender bias across **four dimensions**:

| Dimension | What it catches | Example |
|---|---|---|
| 🔤 **Pronoun asymmetry** | He/she/they imbalance for unnamed subjects | *"The engineer reviewed his code"* |
| 🏷 **Gendered language** | Biased role nouns and coded adjectives | *"The chairman opened proceedings"* |
| 🤖 **Anthropomorphism** | Ships, AI, countries given gendered pronouns | *"She set sail on her maiden voyage"* |
| 🌐 **Domain stereotyping** | STEM defaulting to male, care to female | *"Ask your nurse — she'll explain"* |

You get back:
- A **bias score from 0–100** with a severity tier (Low / Moderate / High / Severe)
- **Colour-coded annotations** highlighting bias directly in the original text
- A **pronoun ratio bar** showing he/she/they distribution
- **Per-phrase explanations** and neutral rewrite suggestions
- **Three overall recommendations** for improving the content
- A **downloadable PDF report**
- **Scan history** saved in your browser

---

## Quick start

### Step 1 — Get a free API key

Go to **[aistudio.google.com/apikey](https://aistudio.google.com/apikey)** and create a free key.  
No credit card. No cost for personal use. Supports ~15 requests/minute.

### Step 2 — Add your key to the file

Open `GenderLens.html` in any text editor and find this line near the top:

```javascript
var KEY = "YOUR_API_KEY_HERE";
```

Replace `YOUR_API_KEY_HERE` with your actual key. Save the file.

### Step 3 — Run it

**Option A — Local server (recommended)**

Chrome blocks API calls from `file://` pages due to CORS. Run a local server instead:

```bash
# Python (comes pre-installed on Mac)
python3 -m http.server 8080

# Then open:
# http://localhost:8080/GenderLens.html
```

**Option B — Deploy to the web**

Upload to any static hosting service (Vercel, Netlify, GitHub Pages) and it will work without a local server. See [Deployment](#deployment) below.

---

## How the scoring works

Scores are calculated mathematically from evidence — not estimated. The model works through five steps:

### Step 1 — Context
Identifies text type (biographical, fictional, editorial, scientific) to avoid false flags. A biography of a named man using "he" throughout is not bias.

### Step 2 — Point allocation

**A. Pronoun asymmetry** (max 30 pts)  
Counts pronouns for unnamed/generic referents only. 45–55% balanced = 0 pts. 96–100% masculine = 30 pts.

**B. Gendered role nouns** (max 25 pts)  
- "mankind", "manpower", "man-hours" → 4 pts each  
- "chairman", "fireman", "stewardess" → 3 pts each  
- Asymmetric adjectives (bossy/emotional applied to women) → 4 pts each  

**C. Anthropomorphism** (max 20 pts)  
- 1 ship/vehicle instance → 1 pt (nautical convention — barely penalised)  
- 1 AI/robot/software using she/her → 4 pts (servile female trope)  
- 3–4 instances same entity → 7 pts  
- 11+ instances → 20 pts  

**D. Domain stereotyping** (max 25 pts)  
- Generic STEM/finance/leadership role assumed male → 5 pts per distinct role  
- Job listing using "he" for the candidate → 8 pts  

### Step 3 — Raw score
`Score = A + B + C + D` (max 100)

### Step 4 — Modifiers
- **Positive practices** subtract points (consistent they/them, neutral role nouns)
- **Severity multiplier**: 1 category × 0.7 | 4 categories × 1.15

### Step 5 — Tier
| Score | Tier | Meaning |
|---|---|---|
| 0–12 | Low | Genuinely neutral — celebrate this |
| 13–30 | Low | Minor isolated issues |
| 31–50 | Moderate | Noticeable pattern, fixable with light editing |
| 51–70 | High | Systematic and pervasive |
| 71–100 | Severe | Egregious, multi-category |

---

## Features

### Core analysis
- Paste text directly or enter any URL for analysis
- URL fetching via Jina AI reader → allorigins → codetabs (three-method fallback chain)
- Automatic model discovery — finds the best available Gemini model on your API key
- Filters out TTS/audio/embedding models automatically
- Retries across model fallbacks on rate limit (429)

### Results display
- Animated bias score with colour-coded gauge
- Pronoun distribution bar (he/she/they counts)
- Four breakdown tiles by bias type
- Context-aware research insight (different fact for tech vs politics vs sport)
- Original text with colour-coded inline highlights (hover for explanation)
- Per-phrase cards: biased phrase, type badge, explanation, neutral suggestion
- Three overall recommendations

### Export & history
- **PDF export** — draws directly with jsPDF, no screenshots, no blank pages
- PDF includes: score, summary, content overview, all flagged phrases, suggestions, annotated excerpt
- **Copy to clipboard** — plain-text report with full findings
- **Scan history** — last 5 analyses saved in browser localStorage, click to reload

### UI
- Light/dark mode toggle (preference saved across sessions)
- Built-in example texts (Tech article, Ship anthropomorphism, Job listing, Science writing, News coverage)
- Works from local server or any deployed URL

---

## Deployment

### Vercel (recommended)

1. Push this repo to GitHub
2. Go to [vercel.com/new](https://vercel.com/new) → import repo
3. Set **Framework Preset** to **Other**
4. Leave Build Command, Output Directory, and Install Command **blank**
5. Click Deploy

Your file will be live at `https://yourproject.vercel.app/GenderLens`  
*(Note: on Vercel, clean URLs require a `vercel.json` — easiest to just access the full filename)*

### Netlify (drag and drop — easiest)

1. Go to [app.netlify.com](https://app.netlify.com)
2. Drag and drop this entire folder onto the deploy zone
3. Done — live in ~10 seconds

### GitHub Pages

1. Go to repo **Settings → Pages**
2. Set Source to **Deploy from branch → main → / (root)**
3. Access at `https://yourusername.github.io/genderlens/GenderLens.html`

---

## File structure

```
genderlens/
├── GenderLens.html     ← The entire app (single file, ~85KB)
├── README.md           ← This file
└── LICENSE             ← MIT
```

That's it. No `node_modules`. No build step. No config files. No dependencies.

---

## Technical notes

### Why XMLHttpRequest instead of fetch()?
Chrome throws a `DataCloneError` when `fetch()` is called from `file://` pages. `XMLHttpRequest` works correctly from both `file://` and `http://localhost` without any restrictions.

### Why a CORS proxy on file://?
When running from `file://`, the page has a `null` origin. Google's API blocks `null` origin requests. The app automatically routes through `corsproxy.io` when it detects `file://` protocol. Running from a real URL (localhost or deployed) bypasses this entirely.

### Model auto-discovery
On load, the app calls `GET /v1beta/models` on your API key to fetch the live list of models available to your account. It filters out TTS, audio, and embedding models, then sorts by speed (Gemini 2.5 Flash → 2.0 Flash → Flash Lite → fallbacks). This means it works correctly regardless of which models Google has released or deprecated.

### PDF generation
Uses jsPDF's drawing API directly — places every element by coordinate rather than screenshotting the DOM. This means it works reliably across all browsers and never produces blank pages.

---

## The research behind the scoring

The calibration examples and thresholds are informed by peer-reviewed research:

- **Gustafsson Sendén et al.** (2015) — "She" and "He" in news media. *Sex Roles*, 72, 40–49. [doi:10.1007/s11199-014-0437-x](https://doi.org/10.1007/s11199-014-0437-x)
- **Asr & Taboada** (2021) — Gender Gap Tracker. *PLOS ONE*. [doi:10.1371/journal.pone.0245533](https://doi.org/10.1371/journal.pone.0245533)
- **Kotek, Dockum & Sun** (2023) — Gender bias and stereotypes in LLMs. *ACM CI '23*. [doi:10.1145/3582269.3615599](https://doi.org/10.1145/3582269.3615599)
- **Gaucher, Friesen & Kay** (2011) — Evidence that gendered wording in job ads deters female applicants. *JPSP*, 101(1). [doi:10.1037/a0022530](https://doi.org/10.1037/a0022530)
- **UNESCO** (2019) — I'd Blush If I Could: closing gender divides in digital skills through education.
- **Archer et al.** (2022) — Masculine leadership titles undermine women's leadership. University of Houston.

---

## Contributing

Contributions welcome. Most useful improvements:

- **Better prompt calibration** — if you find systematic over- or under-scoring for a text type, open an issue with examples
- **Additional bias types** — intersectional bias, racial bias, ableism in language
- **Language support** — the prompt currently works best on English
- **UI improvements** — keeping it as a single file is a constraint worth maintaining

If you improve the scoring prompt, please include before/after score examples in your PR.

---

## License

MIT — free to use, modify, and distribute. See [LICENSE](LICENSE).

---

*Made by [Anvi Karanjkar](https://www.linkedin.com/in/anvi-karanjkar)*
