# GKVERSE — The Knowledge Expedition

A neo-brutalist prehistoric XAT GK expedition. A cinematic percentage loader assembles the GKVERSE wordmark before revealing a forest-backed home screen; the full-width glass navigation stays available as you scroll through large, layered GK topic cards. Study using short or full practice trails, previous-year questions, a 20-question / 10-minute simulation, a searchable answer library and a mistake recovery mode.

## Static GK expansion (December 2026)

The original 764 questions are preserved, and 1,357 new text-based static GK MCQs from the 59-page T.I.M.E. booklet `SM1002211_Chapters.pdf` have been added, bringing the bank to **2,121 questions**. New questions have page labels and answer briefings; no new current affairs were added. Existing historical PYQs and earlier current affairs remain unchanged. Historical dated sports events and awards are included; time-sensitive statistics and appointments are excluded. See `static-expansion-report.json` for coverage, skipped candidates, and deduplication/quality-review details. Broad coverage is not exhaustive line-by-line conversion; some dated, ambiguous or unreliable source entries and incomplete rows were omitted. Answers follow the source and have not been independently fact-checked. Automated semantic deduplication is approximate.

## Run on Ubuntu, Windows or macOS

1. Extract the ZIP. Open the `gkverse` folder in VS Code or a terminal.
2. Run `python3 -m http.server 8000` (Ubuntu/macOS) or `py -m http.server 8000` (Windows).
3. Open http://localhost:8000 in Chrome or Edge. Do not double-click index.html; browsers can block JSON/module loading from file URLs.
4. The GKVERSE wordmark forms in the cinematic loader, then the home screen opens directly.

No npm install, backend, WebGL, or external image assets are required. The cinematic loading sequence and animated typography use local CSS and JavaScript. GSAP and ScrollTrigger are optional enhancements loaded from jsDelivr; the interface and quiz remain usable without them. Domain JSON files are fetched on demand and cached in memory. Progress and XP are saved locally in the current browser.

## Deploy on Netlify

The included `netlify.toml` configures the repository root as the publish directory; no build command or package installation is needed. Connect the repository in Netlify or deploy the project folder directly. Keep the `data/` and `assets/` directories alongside `index.html` so the question banks and forest artwork resolve correctly.

## Data coverage

See `coverage.json` for the source-by-source extraction counts and omissions. The bank includes all 76 questions from the Supergrads practice PDF and all 25 from the XAT 2027 practice PDF before duplicate merging, 70 keyed webinar practice questions before deduplication, selected converted 2002 webinar prompts, GK-only questions from 2013, 2016, 2017, 2023, 2025 and 2026 papers, plus MCQs generated from readable static GK tables. The 2014, 2015 and 2018 uploads are Quant-only. The two 2016 PDFs have identical hashes. The question bank is text-based, not screenshots. Matching/image questions with missing context, incomplete static table rows and image-only military exercise pages are omitted. Some unkeyed webinar prompts were too ambiguous to convert. Original source answer keys are retained; historical questions and 2021 notes should be read in their source-year context, not as current-affairs updates. Not every fact or automatically generated distractor has been independently checked. Some items provide the keyed answer rather than a full conceptual explanation. Deduplication uses exact/near-exact matching and selected concept merges, not an exhaustive human semantic review. Source labels and duplicate aliases are included in JSON.

## Project structure
- `index.html`: website, cinematic loader, centered home screen and topic cards
- `style.css`: responsive visual system and animation fallback
- `app.js`: domain loading, quizzes, local progress, flight modes
- `assets/forest-canopy.svg`: original layered forest and branch artwork
- `data/manifest.json`: domain inventory
- `data/*.json`: domain question banks
- `coverage.json`: source coverage and omissions

## Verification
The local server and browser-rendered expedition page were smoke-tested. The quiz data and interactions remain local; optional motion enhancements may be skipped if the CDN is unavailable.

For personal study; respect the original source publishers' rights before distributing their material.
# xat-gk
