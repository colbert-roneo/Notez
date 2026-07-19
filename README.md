# Kerala PSC Prep — Study App

A complete study app for the Kerala PSC Degree Level / Company-Corporation Board
syllabus: **12 subjects, 88 chapters, 774 practice MCQs, ~36 hours of notes**.
The original 8 subjects came from your project files; 4 subjects and 21 chapters
were added to close gaps against the official PSC syllabus (see below).

## What's in this folder

```
index.html              <- the entire app (open this to use it)
manifest.json            <- makes it installable on Android/iOS/desktop
sw.js                     <- offline support (service worker)
icons/                    <- app icons
source/                   <- editable source (see "Making changes" below)
```

## Using it right now

Just open `index.html` in Chrome (on your phone or computer). Everything —
all 88 chapters, every MCQ — is bundled inside that one file, so it works
completely offline, no internet or install required.

## What was added, and why

Checked against the official Kerala PSC Degree Level Prelims/Mains and Company/Corporation
Board syllabus (keralapsc.gov.in), four areas were completely or largely missing from the
original 67 chapters. All new content carries a green **NEW** badge in the app.

| Added | Chapters | Why |
|---|---|---|
| **Arithmetic & Mental Ability** (new subject) | 7 | Worth 10–20 marks depending on the exam variant; was 100% absent |
| **General English** (new subject) | 5 | Worth 10–20 marks; was 100% absent |
| **Computer Awareness** (new subject) | 2 | Named GK topic ("Basics of Computer"); was 100% absent |
| **Arts, Culture & Sports** (new subject) | 3 | Named GK topic; only lightly touched elsewhere |
| Indian History — Ch.3 | 1 | Filled an actual gap in your files: Modern India / the freedom struggle was missing between Medieval India and Kerala History |
| Indian History — Ch.7 | 1 | Travancore/Cochin administrative history, the Aikya Keralam movement, and Kerala after 1956 — a specifically named syllabus topic the existing Kerala Renaissance chapters don't cover |
| Geography — Ch.7 | 1 | Dedicated Kerala physical geography (districts, rivers, physiography) — named separately in the syllabus from general Indian geography |
| Indian Polity — Ch.19 | 1 | RTI, Lokpal/Lokayukta, IAS/IPS, e-governance — "Civics" topics distinct from pure constitutional structure |

**Not added, on purpose:** the Regional Language paper (Malayalam/Kannada/Tamil, ~10 marks)
tests actual language proficiency rather than memorisable facts, so it doesn't suit this
notes-and-MCQs format — a dedicated language workbook will serve you better there. Current
Affairs also wasn't expanded, since it ages within months; treat it as a section to top up
separately as your exam date approaches.

## Installing it as an app on Android (no coding, 30 seconds)

This is a **Progressive Web App (PWA)**, which Android treats as a real,
installable app once it's hosted online (a plain local file can't trigger
the install prompt — Android requires a real URL for that):

1. Upload this whole folder to any free static host — the easiest is
   [Netlify Drop](https://app.netlify.com/drop): drag the folder in, get a
   live URL in seconds. (GitHub Pages and Vercel work too.)
2. Open that URL on your Android phone in Chrome.
3. Tap the **⋮** menu → **Install app** (or you'll see an automatic install
   banner). It's added to your home screen, opens full-screen with no
   browser bar, and works offline after the first load.

This is the fastest path and is genuinely indistinguishable from a native
app in daily use.

## Getting an actual `.apk` file

I want to be upfront about one thing: I can't compile a real `.apk` binary
myself — that requires the Android SDK and build toolchain, which isn't
something I have access to. Converting a PWA into a signed `.apk` is a
well-established, free process though, and only takes a few minutes once
the app is hosted (step 1 above):

1. Go to **[pwabuilder.com](https://www.pwabuilder.com)**.
2. Paste in your hosted URL and click **Start**.
3. Click the **Android** package option, then **Generate**.
4. Download the signed `.apk` (or `.aab` for the Play Store) it produces.

PWABuilder is Microsoft's official open-source tool for exactly this
conversion, and it packages the manifest + service worker already included
in this folder automatically — you shouldn't need to configure anything.

## Features

- **Select exam → browse subjects → pick a chapter** — exactly the flow you asked for, built to hold more exams later
- All 88 chapters render with their original designs and interactive MCQs intact
- New subjects/chapters are marked with a **NEW** badge so it's obvious what changed
- Search across every chapter's full text
- Bookmarks, per-chapter completion tracking, and a subject-by-subject progress dashboard
- Dark/light mode, adjustable text size, offline support
- Progress is saved on your device (localStorage) and survives closing the app

## Making changes later

The `source/` folder has the unminified pieces:
- `app.css` — all styling
- `app.js` — all app logic (navigation, search, progress, etc.)
- `data.js` — the extracted + generated chapter content as structured JSON
- `shell.html` — the page skeleton
- `assemble.py` — combines the three into `index.html`
- `extract.py` — rebuilds `data.js` from `/mnt/project`'s original HTML files *and* `newcontent/out/` (needs both available)
- `gen_icons.py` — regenerates the app icons
- `newcontent/generator.py` — a reusable Python function that renders a chapter's HTML/CSS from structured content, matching the original design system exactly (colors, fonts, hero, MCQs, etc.)
- `newcontent/gen_*.py` — the structured content + calls to `generator.py` that produced all 21 new chapters; edit these (or copy the pattern) to add more chapters or a 13th subject later

To rebuild after editing `app.css`/`app.js`/`shell.html`, run `python3 assemble.py`
from inside `source/` with all four files in the same folder — it writes a fresh `index.html`.
To add more content, edit/add a `gen_*.py` file, run it to produce new chapter HTML in
`newcontent/out/`, then re-run `extract.py` followed by `assemble.py`.
