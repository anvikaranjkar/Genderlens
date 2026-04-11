# GenderLens — AI Gender Bias Detector

> Paste any text or website URL and get a detailed report on gender bias — score, highlighted phrases, and rewrite suggestions. Powered by Google's free Gemini AI.

[![Made by Anvi Karanjkar](https://img.shields.io/badge/Made%20by-Anvi%20Karanjkar-b83820?style=flat-square)](https://www.linkedin.com/in/anvi-karanjkar)
[![Powered by Gemini](https://img.shields.io/badge/Powered%20by-Google%20Gemini-4285F4?style=flat-square&logo=google)](https://aistudio.google.com)
[![Zero dependencies](https://img.shields.io/badge/Dependencies-Zero-success?style=flat-square)](GenderLens.html)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](LICENSE)

---

## What does it do?

GenderLens analyses text for four types of gender bias:

- **Pronoun imbalance** — e.g. using "he" for every unnamed engineer or scientist
- **Gendered words** — e.g. "chairman", "mankind", "manpower"
- **Anthropomorphism** — e.g. calling a ship or AI assistant "she"
- **Domain stereotyping** — e.g. assuming nurses are female, CEOs are male

It gives you a **score from 0–100**, colour-coded highlights in the original text, an explanation for every flagged phrase, and neutral rewrite alternatives.

---

## How to set it up

There are **two ways** to use GenderLens. Pick whichever suits you.

---

### Way 1 — Open it on your laptop (no hosting needed)

This is the easiest way to try it out.

#### Step 1 — Download this project

Click the green **Code** button at the top of this page → **Download ZIP**.

Unzip the folder somewhere on your computer.

---

#### Step 2 — Get a free API key from Google AI Studio

GenderLens uses Google's Gemini AI to analyse text. You need a free API key to connect to it.

1. Go to **[aistudio.google.com/apikey](https://aistudio.google.com/apikey)**
2. Sign in with any Google account (Gmail works fine)
3. Click **Create API key**
4. A long string of letters and numbers will appear — copy the whole thing

> Keep this key private. Don't share it or post it publicly.

---

#### Step 3 — Add your key to the file

Open `GenderLens.html` in a text editor and paste your key in.

**On Mac — using TextEdit:**
1. Right-click `GenderLens.html` → **Open With** → **TextEdit**
2. Press **Cmd + F**, search for: `YOUR_API_KEY_HERE`
3. Replace it with your actual API key
4. Press **Cmd + S** to save

**On Windows — using Notepad:**
1. Right-click `GenderLens.html` → **Open With** → **Notepad**
2. Press **Ctrl + F**, search for: `YOUR_API_KEY_HERE`
3. Replace it with your actual API key
4. Press **Ctrl + S** to save

**Using VS Code:**
1. Open the folder in VS Code
2. Press **Ctrl + F** (or **Cmd + F** on Mac), search for `YOUR_API_KEY_HERE`
3. Replace it with your key and save

The line you are editing looks like this:

```javascript
var KEY = "YOUR_API_KEY_HERE";
```

After editing it should look like this (your key will be different):

```javascript
var KEY = "AIzaSyBxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx";
```

---

#### Step 4 — Run it

> **Why can't I just double-click the file?** Chrome blocks API calls from files opened directly off your computer. Running a local server (below) fixes this in about 10 seconds.

**On Mac:**

1. Open **Terminal** — press `Cmd + Space`, type `Terminal`, press Enter
2. Type `cd ` (with a space), then drag the GenderLens folder into the Terminal window — the path fills in automatically
3. Press Enter, then run:
   ```
   python3 -m http.server 8080
   ```
4. Open Chrome and go to: `http://localhost:8080/GenderLens.html`

**On Windows:**

1. Open **Command Prompt** — press Windows key, type `cmd`, press Enter
2. Navigate to the folder:
   ```
   cd C:\Users\YourName\Downloads\genderlens
   ```
3. Run:
   ```
   python -m http.server 8080
   ```
4. Open Chrome and go to: `http://localhost:8080/GenderLens.html`

**Using VS Code (easiest option):**

1. Install the **Live Server** extension (search for it in the Extensions tab)
2. Open `GenderLens.html` in VS Code
3. Click **Go Live** in the bottom right corner of VS Code
4. It opens automatically in your browser — done

---

#### Step 5 — Start analysing

You should now see GenderLens in your browser.

- **Paste text** tab: paste any article, job listing, or copy and click **Analyse for bias**
- **Enter URL** tab: paste a link to any webpage (e.g. a Wikipedia article) and it will fetch and analyse it automatically
- Try the **example buttons** (Tech article, Job listing, etc.) to see it work right away without pasting anything

---

### Way 2 — Deploy it online so others can use it

If you want to share GenderLens via a link, deploy it for free on Vercel.

> Complete Steps 2 and 3 above first (getting and adding the API key).

1. Push this project to a GitHub repo
2. Create a free account at **[vercel.com](https://vercel.com)**
3. Go to **[vercel.com/new](https://vercel.com/new)** → import your repo
4. Set **Framework Preset** to **Other**
5. Leave Build Command, Output Directory, and Install Command **completely blank**
6. Click **Deploy**

Your GenderLens will be live at `https://yourproject.vercel.app`. The `vercel.json` in this repo handles routing automatically.

**Alternatively — Netlify drag and drop (even easier, no GitHub needed):**

1. Go to **[app.netlify.com](https://app.netlify.com)**
2. Drag the entire project folder onto the page
3. It's live in about 10 seconds

---

## What you get in the results

| Section | What it shows |
|---|---|
| **Score (0–100)** | How biased the text is, with a severity tier |
| **About this text** | Plain-English summary of what the content is about |
| **Bias summary** | What specifically drove the score |
| **Pronoun ratio** | Visual bar showing he / she / they counts |
| **Flagged phrases** | Every biased phrase with an explanation and neutral rewrite |
| **Recommendations** | Three specific things to change |
| **Annotated text** | Original text with bias colour-highlighted |
| **Export PDF** | Download a formatted report to share |

---

## Score guide

| Score | Tier | What it means |
|---|---|---|
| 0–12 | 🟢 Low | Genuinely neutral — good writing |
| 13–30 | 🟢 Low | One or two minor issues |
| 31–50 | 🟡 Moderate | Noticeable pattern, fixable with light editing |
| 51–70 | 🟠 High | Systematic and pervasive |
| 71–100 | 🔴 Severe | Egregious, multiple categories at once |

---

## Common problems

**"Network error" or "Blocked"**  
You opened the file directly (address bar shows `file://`). Run the local server as in Step 4.

**"Invalid API key"**  
Check you copied the full key with no extra spaces. Verify at [aistudio.google.com/apikey](https://aistudio.google.com/apikey).

**"Rate limit hit"**  
The free Gemini tier allows ~15 requests per minute. Wait 30 seconds and try again.

**URL tab can't fetch the page**  
Some sites block automated access. Copy and paste the text manually into the Paste text tab instead.

---

## Files in this repo

```
genderlens/
├── GenderLens.html   ← The entire app (one file, ~85KB)
├── vercel.json       ← Routes the root URL to the app on Vercel
├── README.md         ← This file
└── LICENSE           ← MIT
```

No `node_modules`. No build step. No framework. Just one HTML file.

---

## Related

**[The Language of Bias](https://github.com/anvikaranjkar/genderlens)** — An interactive educational guide to gender bias in language: what it is, the four pillars, media statistics, real examples, a quiz, and a full A–Z glossary.

---

## License

MIT — free to use, modify, and share.

---

*Made by [Anvi Karanjkar](https://www.linkedin.com/in/anvi-karanjkar)*
