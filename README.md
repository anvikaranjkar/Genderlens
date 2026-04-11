# GenderLens — AI Gender Bias Detector

> Paste any text or URL and get a full analysis of gender bias — pronoun imbalances, gendered language, anthropomorphism, and stereotyping — powered by Google Gemini AI.

[![Made by Anvi Karanjkar](https://img.shields.io/badge/Made%20by-Anvi%20Karanjkar-b83820?style=flat-square)](https://www.linkedin.com/in/anvi-karanjkar)
[![Powered by Gemini](https://img.shields.io/badge/Powered%20by-Google%20Gemini-4285F4?style=flat-square&logo=google)](https://aistudio.google.com)
[![Zero dependencies](https://img.shields.io/badge/Zero%20dependencies-one%20HTML%20file-success?style=flat-square)](GenderLens.html)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](LICENSE)

---

## Before you start

This tool needs a **Google AI Studio API key** to work. It is completely free, takes about 3 minutes to get, and does not require a credit card. Follow the steps below and you will be up and running.

---

## Step 1 — Get your free API key

**1.1** Open your browser and go to:
```
https://aistudio.google.com/apikey
```

**1.2** Sign in with any Google account (Gmail works perfectly)

**1.3** You will see a page titled **"API keys"**. Click the blue **"Create API key"** button

**1.4** A popup will appear — click **"Create API key in new project"**

**1.5** Your key will appear on screen. It looks something like this:
```
AIzaSyBxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

**1.6** Click the **copy icon** next to it to copy the key. Keep this tab open.

> ✅ Free tier gives you ~15 requests per minute — plenty for personal use. No credit card needed.

---

## Step 2 — Download the file

**2.1** On this GitHub page, click the green **"Code"** button (top right)

**2.2** Click **"Download ZIP"**

**2.3** Find the downloaded ZIP in your Downloads folder and unzip it by double-clicking

**2.4** You now have a folder with three files:
- `GenderLens.html` — the app
- `README.md` — this file
- `LICENSE`

---

## Step 3 — Add your API key to the file

You need to open `GenderLens.html` in a text editor and paste your key in.

### On Mac

**Right-click** on `GenderLens.html` → **Open With** → **TextEdit**

If it opens looking strange (formatted), go to the menu bar: **Format → Make Plain Text**

### On Windows

**Right-click** on `GenderLens.html` → **Open with** → **Notepad**

### If you have VS Code

Drag `GenderLens.html` onto the VS Code icon, or right-click → **Open with Code**

---

**3.1** Once the file is open, press **Cmd+F** (Mac) or **Ctrl+F** (Windows) to search

**3.2** Search for exactly this:
```
YOUR_API_KEY_HERE
```

**3.3** You will find this line near the very top of the file:
```javascript
var KEY = "YOUR_API_KEY_HERE";
```

**3.4** Select `YOUR_API_KEY_HERE` and replace it with your actual key:
```javascript
var KEY = "AIzaSyBxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx";
```

**3.5** Save the file — **Cmd+S** (Mac) or **Ctrl+S** (Windows)

> ✅ Done. You only need to do this once.

---

## Step 4 — Open the app

You cannot simply double-click the HTML file because Chrome blocks API calls when a page is opened directly from your hard drive. You need to run a quick local server instead. Choose one of the options below.

### Option A — VS Code + Live Server (easiest, recommended)

If you do not have VS Code, [download it free here](https://code.visualstudio.com/).

**4.1** Open VS Code

**4.2** Click the **Extensions** icon in the left sidebar (looks like four squares), or press **Cmd+Shift+X** / **Ctrl+Shift+X**

**4.3** Search for **"Live Server"** and install the one by **Ritwick Dey**

**4.4** Open your `GenderLens.html` file in VS Code

**4.5** Right-click anywhere inside the file and click **"Open with Live Server"**

**4.6** Your browser opens automatically at `http://127.0.0.1:5500/GenderLens.html` — the app is running

### Option B — Terminal / Command Prompt (no extra software needed)

Python comes pre-installed on Mac. On Windows, [download it free here](https://www.python.org/downloads/) if you don't have it.

**On Mac:**

**4.1** Open **Terminal** — press **Cmd+Space**, type `Terminal`, press Enter

**4.2** Type this command to navigate to your file's folder (adjust the path to match where yours is):
```bash
cd ~/Downloads/genderlens-detector-repo
```

**4.3** Start the server:
```bash
python3 -m http.server 8080
```

**4.4** Open your browser and go to:
```
http://localhost:8080/GenderLens.html
```

**On Windows:**

**4.1** Press the **Windows key**, type `cmd`, press Enter

**4.2** Navigate to the folder:
```cmd
cd C:\Users\YourName\Downloads\genderlens-detector-repo
```

**4.3** Start the server:
```cmd
python -m http.server 8080
```

**4.4** Open your browser and go to:
```
http://localhost:8080/GenderLens.html
```

---

## Step 5 — Using the app

**5.1** When it loads, the top-right status pill shows **"Connecting…"** for a moment, then switches to the model name (e.g. `gemini-2.0-flash`). This confirms your key is working.

**5.2** **To analyse text:** click the "Paste text" tab, paste anything in, click **"Analyse for bias"**

**5.3** **To analyse a website:** click the "Enter URL" tab, paste a web address, click **"Analyse for bias"**

**5.4** Results appear in 5–10 seconds and include:
- A bias **score from 0–100** with a colour-coded tier
- Your text **highlighted and annotated** — hover over underlined phrases for the explanation
- Every **flagged phrase** with its type, explanation, and a neutral rewrite suggestion
- Three **overall recommendations**
- An **Export PDF** button for a formatted downloadable report

**5.5** Try the built-in **example chips** below the input box first — they load pre-written text so you can see the tool in action immediately without typing anything.

---

## Troubleshooting

**"API key error" or nothing connects**
Double-check you copied the full key including the `AIzaSy` prefix. Make sure there are no spaces before or after it in the file.

**"Request blocked — CORS or network issue"**
You are opening the file by double-clicking it. Use the Live Server or Terminal method from Step 4 instead.

**"Could not fetch that URL"**
Some websites block automated requests. Copy and paste the article text into the "Paste text" tab directly.

**Status pill stuck on "Connecting…"**
Check your internet connection. If it is fine, go back to [aistudio.google.com/apikey](https://aistudio.google.com/apikey) and make sure your key is active.

**Rate limit message**
You have hit the free tier limit (15 requests/minute). Wait 60 seconds and try again. The app tries backup models automatically before showing this error.

---

## What the score means

| Score | Level | What it means |
|---|---|---|
| 0–12 | Low | Genuinely neutral language |
| 13–30 | Low | One or two minor isolated issues |
| 31–50 | Moderate | Noticeable pattern — worth addressing |
| 51–70 | High | Systematic bias throughout |
| 71–100 | Severe | Pervasive, multi-category bias |

---

## The four things it detects

| Type | What it catches | Example |
|---|---|---|
| Pronoun asymmetry | "He" used for unnamed generic people | *"The engineer reviewed his code"* |
| Gendered language | Words with male defaults and neutral alternatives | *"The chairman opened proceedings"* |
| Anthropomorphism | Ships, AI, countries given gendered pronouns | *"She set sail on her maiden voyage"* |
| Domain stereotyping | Fields assumed to belong to one gender | *"Ask your nurse — she'll explain"* |

---

*Made by [Anvi Karanjkar](https://www.linkedin.com/in/anvi-karanjkar)*
