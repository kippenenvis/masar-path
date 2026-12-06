# Masar Path · مسار

A Duolingo-style Arabic (MSA) learning app built on Core Course vocabulary from the
Mufradat flashcard site. The original site isn't touched; this is a separate app.

## Run / build
```
npm install
npm run dev        # local dev server
npm run build      # outputs the deployable static folder: static-site/
npx vite preview   # or: cd static-site && python3 -m http.server 8080
```
`static-site/` is fully static (relative paths), so it works on any static host (Netlify drop, GitHub Pages,
Cloudflare Pages, S3, a Grok app-builder project's public folder, etc.). Progress is saved in localStorage.

## Data
- `src/data/vocab.json`: merged data used by the app (chapters with unit, source and status, plus words).
- `src/data/site-original-vocab.json`: raw extraction of all 1,018 entries + deck list from the Mufradat site.
- Units 1–3 (ch 1–8, 11–15) plus the Unit 2 review, Assyrian months and textbook extras come from the user's site.
- Ch 9–10 and Units 4–6 (ch 16–30) come from the public preview of the Brainscape deck
  a Brainscape public preview pack (https://www.brainscape.com/packs/6944274). Only the first ~24 cards per chapter are
  public, so those chapters are marked `status: "partial"` with `sourceTotal`.

## Listen tab and per-word audio
`scripts/copy-listen.mjs` runs after `vite build` and copies `manifest.json`, `keywords.json`, `word-audio-map.json`,
`ATTRIBUTION.md` and `mp3/` from `$LISTEN_DIR` (default `/workspace/msa-audio`) into `static-site/listen/`.
`originals/` and zip files are never copied.
- Every vocab word has a mapped clip (human recording or Nabra-7M-Distill TTS). Lessons, listen-and-pick, practice and
  the lesson-complete review play that mp3; browser `speechSynthesis` is only a fallback if a clip is missing.
- Autoplay when a word first appears in a prompt (after the first user tap unlocks audio), except on screens where the
  audio would reveal the answer (English→Arabic, match). Sound can be turned off in Profile → Settings (on by default).
- Clips tab shows human recordings only, with an optional "Show AI voice" toggle. Keywords are built from human clips.
- Credits: human speakers with source and license links, plus a separate "AI-generated audio" section (Nabra-7M-Distill,
  Apache-2.0). ShareAlike applies only to the CC BY-SA human clips.
Without a manifest the tab shows a placeholder.

## Learning model
- Path: one node per chapter, locked until the previous chapter is finished (Profile → "Unlock all" to skip).
- Each chapter = lessons of ~8 new words → 13 exercises (+ re-asked mistakes): Arabic→English, English→Arabic,
  listen-and-pick (speechSynthesis ar-SA, same as the original site), match pairs, word bank, typed answer
  (lenient: ignores case, punctuation, articles, "to ", parentheses, small typos; Arabic ignores harakat/alef forms).
- Hearts: 5, lose one per mistake, refill 1 every 30 min; Practice sessions are heart-free and earn a heart.
- XP: 10 per new lesson (5 on replays), +5 perfect, +2 for 8-in-a-row. Daily goal (10/20/30/50), streak, weekly chart.
- Spaced repetition: Leitner boxes (0,1,2,4,8,16,32 days) per word → "Weak words", "Review mistakes", "Mixed review".

## Paths, word browser and quiz (Dec 2026)

- **Three paths**, each with its own saved progress and a reset button (path page bottom, and Profile → Reset a path):
  **Core Course**, **Themes** (`src/data/themes.json`: Travel, Airport Announcements, Hobbies, Daily Activities × verbs/nouns/adjectives/adverbs, plus announcement phrases) and **Verbs** (built in `src/lib/data.js` from Core Course verbs + Theme-path verbs, sets of ~20).
- **Words tab**: browse by path → unit → chapter, filter by word type and theme, search Arabic/English/transliteration, flashcards and practice per group.
- **Quiz** (Practice tab): pick path/unit/chapter/word type and 10/20/30 questions; scored at the end, missed words can be reviewed.
- Themed words reuse existing vocab where possible; new ones were verified on Wiktionary (spelling, vowels, sense, present tense). Airport phrases cite their source page (`srcUrl`). Build scripts live in `/workspace/masar-themes-work/`.
- Parts of speech were auto-tagged for the previously untagged Brainscape-preview words (`posTagged: "auto"`).
- Themed audio: `public/listen-themes/` (AI TTS, Nabra-7M-Distill; see its ATTRIBUTION.md).
