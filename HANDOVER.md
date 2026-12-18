# Handover: build the same app for French, taught from Spanish

This document hands over **Phûut Thai**, a speaking-and-listening Thai course that runs as a phone app, so that you can build its twin: **French for Spanish speakers**.

- **Source code (public):** https://github.com/nicolasbrocard/thai-language-app
- **Live original to try on your phone:** https://nicolasbrocard.github.io/thai-language-app/
- MIT licensed (see `LICENSE`). Copy it, change it, make it yours; keep the licence file in your copy.

It has two parts. **Part 1 is for you** (the human): accounts, getting the code, putting it online, installing it on a phone. **Part 2 is for Claude**: the full brief. You do not need to understand Part 2, only to hand it over.

You can ask Claude to translate this document into Spanish at any point.

---

# Part 1. For you

## What you are getting

A single web page that behaves like an app:

- No server, no database, no account, no monthly cost. Hosting is free.
- Installs on the phone's home screen, opens full screen, works offline after the first visit.
- Audio comes from the phone's own built-in voices. Speaking is checked with the phone's own speech recognition.
- Progress is saved on the phone. Settings has a backup code to move it to another phone.
- The whole course is one text file (`src/content.js`). The engine is another (`src/app.js`). About 1,000 lines in total, no frameworks.

## What you need

1. A free **GitHub** account (github.com). This stores the code and hosts the app.
2. **Claude Code**. The easiest is the web version at claude.ai/code, which needs a paid Claude plan. The desktop app or terminal version work the same way.

## Step by step

**1. Copy the code into your account.** Open the source link above, click **Fork** (top right), and name your copy, for example `french-app`. Then in your copy: **Settings → General → Default branch → rename it to `main`** (the original has an odd branch name left over from an older project).

**2. Open your copy in Claude Code.** At claude.ai/code, connect GitHub when asked, pick your `french-app` repository, and paste this as your first message:

```text
Read HANDOVER.md in this repository from top to bottom, then follow Part 2.
I am the owner of this fork. Start with the questions in section 2.4,
then build the French-from-Spanish version exactly as specified.
Talk to me in Spanish.
```

**3. Answer Claude's few questions** (app name, and three or four yes/no design points). Then let it work. Expect a first complete version in one long session, and a second session for polishing after you have tried it on your phone.

**4. Put it online (free).** Ask Claude to merge its work into `main`, then in your repository on GitHub: **Settings → Pages → Build and deployment → Deploy from a branch → `main`, folder `/ (root)` → Save.** After a minute or two the app is live at:

```text
https://YOUR-GITHUB-USERNAME.github.io/french-app/
```

Every later change Claude merges into `main` goes live automatically within a minute or two.

**5. Install it on your phone.**

- **Android:** open the link in Chrome → menu **⋮ → Add to Home screen → Install**.
- **iPhone:** open the link in **Safari** → **Share → Add to Home Screen**.

From then on it opens like any app and works without internet.

## "Online" or "local on the phone"?

These are not really two options. **Hosting it and then installing it is how it gets onto the phone locally.** After step 5 the app and your progress live on the phone and work offline. The website is just the delivery route, and the way updates arrive.

If you want no hosting at all: `index.html` is fully self-contained, so you can send that one file to your phone and open it in the browser. It will play, but as a plain file it cannot be installed, the microphone check will not work, and some phones do not save progress reliably. Fine for a quick look, not for daily use. Any other free static host (Netlify, Cloudflare Pages) works exactly like GitHub Pages if you prefer one.

## Things to know before you start

- **Voices.** French voices come pre-installed on practically every phone, so audio should just work (Thai often needed a download). Voice quality depends on the phone.
- **Microphone check.** Works in Chrome on Android. On iPhone it is unreliable inside an installed app; the app then falls back to "say it, then compare yourself", which works well.
- **Progress is per phone.** Clearing the browser's data erases it. Use the backup code in Settings now and then.
- **Have a French speaker read the course once.** Claude writes good French, but a course teaches every mistake it contains to every learner. The person who gave you this is French. Use them.
- **Private use is simple; publishing widely is not.** If you ever want it in an app store or to charge for it, that is a different project.

---

# Part 2. For Claude: the brief

You are building the French-for-Spanish-speakers twin of the app in this repository. The owner wants **the same app**: same method, same screens, same exercise types, same look, same engine. Do not redesign, modernise, add a framework, add features or "improve" anything. Change only what the new language pair forces, as listed in 2.3, plus what the owner decides in 2.4.

## 2.1 Read first

Read all of these completely before changing anything:

| File | What it is |
|---|---|
| `README.md` | The teaching method in one table |
| `src/content.js` | The entire course: `LEX` (lexicon) and `COURSE` (units → lessons) |
| `src/app.js` | The engine: state, speech, spaced repetition, every screen and exercise |
| `src/app.css` | All styling, light and dark themes |
| `build.mjs` | Bundles `src/` into one self-contained `index.html` |
| `sw.js`, `manifest.webmanifest`, `icon-*.png` | Install-to-home-screen and offline support |

Then run `node build.mjs`, open `index.html` in a phone-sized browser viewport and play lesson 1 to the end, the Practice tab and Settings. You are cloning a feel, not only a file layout.

## 2.2 What stays exactly the same

**Architecture.** Vanilla JS, no dependencies, no bundler beyond `build.mjs`, one self-contained `index.html` committed at the repository root, service worker (network first, cache fallback), web manifest, `localStorage` state, base64 backup code.

**Method** (the reason the app works):

- Audio first. The learner hears before reading, and recalls out loud before seeing the answer.
- One idea per lesson, explained in a short tip, then known words recombined into new sentences (`mix`).
- Mistakes are re-queued in the session and come back sooner in review.
- Spaced repetition with gaps of 0, 1, 2, 4, 8, 16, 32, 64 days; a miss drops two boxes.
- Daily goal in XP (20 / 40 / 80), streak, 7-day strip, 90 days of history.

**Screens.** Onboarding (3 steps: welcome, one question about the speaker, sound check). Home with three tabs: Learn (today's session, goal, unit list), Practice (review, hands-free listen-and-repeat, speaking drill, dialogue replay), Words (searchable phrasebook with memory strength). Settings sheet. Session runner with progress bar, two-tap quit, feedback footer, completion screen.

**Exercise types**, unchanged in behaviour: `tip`, `learn`, `listen` (hear → choose the meaning), `pick` (meaning → choose among sounds), `build` (tiles), `dictate` (tiles from audio), `speak` (microphone or self-check), `dialogue` (listen through, then play role B), and the one-off intro screen shown before lesson 1.

**Lesson recipe** in `buildLesson()`: unchanged. Same for `startToday`, `startReview`, `distractors`, grading and XP.

**Course shape.** 10 units × 3 lessons = 30 lessons. Every lesson has a tip, 6 to 9 new items and 3 to 7 `mix` sentences. The third lesson of every unit ends with a dialogue of about 6 lines where the learner plays speaker B. The original totals 226 items, 164 mix sentences, 197 lexicon entries, 10 dialogues. Land close to that.

**Visual design.** Same layout, spacing, components, fonts and light/dark themes. Keep the colour tokens unless the owner asks for a new brand colour in 2.4.

## 2.3 What the new language pair forces you to change

The original teaches a tonal language in a foreign script to English speakers. French for Spanish speakers shares an alphabet, has no tones, has conjugation and gender, and is full of cognates. These are the only places where a straight copy is impossible. Each has a default; follow it unless the owner said otherwise in 2.4.

**1. Languages.**
- Target language: French, `fr-FR` for both speech synthesis and speech recognition.
- Interface language and all glosses: Spanish. Translate every user-facing string in `app.js` (buttons, headings, hints, feedback words, settings labels, aria-labels, the `SMTWTFS` weekday letters, pluralised sentences). Use neutral, warm Spanish with `tú`.
- The hands-free player speaks the prompt in the learner's language: replace the `en-US` path with `es-ES`, falling back to any `es-*` voice.
- `<html lang="es">`. Rename the `en` field and "English" comments to something neutral such as `gl`.

**2. What the learner reads.** The original shows a romanisation as the main line, coloured by tone, with Thai script as an optional small line underneath. French needs no romanisation, but its spelling hides its sound, which is the Spanish speaker's main problem. So keep the two-line structure and the colour idea, with new meanings:

- **Main line: the French text, coloured by sound.** Reuse the five colour slots (`--t-mid/low/fall/high/rise`; rename them) for: normal letters; **silent letters** (dimmed); **nasal vowels** (an, en, on, in, un…); **vowels Spanish lacks** (u, eu, œu, mute e); **buzzing consonants Spanish lacks** (j and soft g, z and s between vowels, v). Mark a compulsory liaison with `‿`.
- **Small line underneath, with the same Show/Hide setting:** an approximate pronunciation written the way a Spanish speaker would read it (*pronunciación figurada*). Be consistent: define the respelling conventions once in a comment at the top of `content.js` and apply them to every entry.
- Store this in `LEX` with a light inline markup of your choosing (for example `peti(t)` for silent letters) and derive the plain spelling by stripping it. Words are still looked up by their plain form.
- Text stays hidden wherever the original hides it (`listen` shows only audio and meanings, `pick` shows "Sound 1, 2, 3"). Audio first still rules.

**3. The intro screen before lesson 1.** "Thai has five tones" becomes a five-row screen on the same layout: the five sound categories above, each in its colour, each with one example word that can be tapped to hear it. Same message as the original: you do not need to study this, notice the colours and copy what you hear. Keep the Settings button that reopens it.

**4. The onboarding question about the speaker.** The original asks man or woman because Thai polite particles and "I" depend on it, and `gendered()` swaps tokens. In French the same question matters for agreement when talking about oneself (*content / contente*, *désolé / désolée*, *prêt / prête*). Keep the question and the Settings switch. Replace the particle logic with a simple variant token, for example `prêt/prête` inside a sentence resolves by speaker, and both forms have lexicon lines. Remove `QWORDS` and `PARTICLES` and the code paths that only served them. Use a gender-neutral name for the sample learner (the original uses "Tom"): for example Alex.

**5. Tokens, spacing and punctuation.** Thai sentences are stored as space-separated words and displayed joined with no spaces and no punctuation. French needs:
- Display joined with spaces, except no space after an elided token (`j'`, `l'`, `d'`, `n'`, `qu'`) so tiles `j'` + `ai` show as `j'ai`.
- Sentence-final `?` and `!` kept out of the tiles but restored on screen and, importantly, in the text sent to speech synthesis, because the voice needs them for question intonation. Follow French spacing before `?` and `!`.
- Fixed chunks as a single token where the original does the same (`s'il vous plaît`, `est-ce que`, `il y a`, `qu'est-ce que`). Choose an internal separator that is not a space.
- Capitalise the first word on screen; tiles stay lower case.
- Avoid inverted questions (`avez-vous`); use intonation and `est-ce que`, which is how people speak and keeps tiles clean.

**6. Speech matching.** Rewrite `norm()`, which currently keeps only Thai characters: lower-case, strip punctuation and apostrophes, strip diacritics, collapse spaces, and convert digits the recogniser returns ("2") to words ("deux") for the numbers taught. Keep the Levenshtein similarity threshold of 0.7 and the five alternatives.

**7. Voice handling.** `thaiVoices()` → French voices, preferring `fr-FR` and a local voice. Rewrite the "no voice on this device" help for French. Test phrases in Settings become French.

**8. Course content.** Write a new course; do not translate the Thai one sentence by sentence. Keep the unit and lesson skeleton, which is survival order and works for any traveller:

| # | Unit (titles shown in Spanish) | Lessons (dialogue in the third) |
|---|---|---|
| 1 | First words | hello and thank you · how are you? · names and where you are from |
| 2 | Want, have, like | je voudrais · vous avez… ? il y a · j'aime, c'est bon |
| 3 | Numbers and money | 1 to 5 · 6 to 100 · how much is it? |
| 4 | Eating out | ordering · with, without, how you want it · hungry, full, the bill |
| 5 | Getting around | where is…? · straight, left, right · metro, train, station, airport |
| 6 | Understanding and help | I don't understand · how do you say…? · when something is wrong |
| 7 | Time | today and tomorrow · what time? · wait, already, not yet |
| 8 | People | family and friends · saying nice things · work and home |
| 9 | Shopping and hotels | buying and paying · colours and comparing · at the hotel |
| 10 | Real conversation | what I think · why, because, but · goodbyes |

Content rules:

- **Local reality.** Euros, no bargaining (replace with "too expensive, do you have something cheaper?"), French food and places. "Not too spicy" becomes the French equivalents: without / with, allergies, how the meat is cooked, still or sparkling.
- **Tips are contrasts with Spanish.** One per lesson, two or three sentences, the same friendly voice as the originals. Good material: the subject pronoun is compulsory; `ne … pas` wraps the verb and spoken French drops `ne`; `du / de la / des`; `on` for "we"; 70, 80, 90; `c'est` versus `il est`; liaison; false friends that fit the lesson. Where the original says "Thai grammar is a handful of patterns", the honest French equivalent is "you already know half of it from Spanish; here is the half that bites".
- **Keep the grammar small on purpose.** Thai verbs never change, French verbs do. Stay with `je`, `vous`, `c'est`, `il y a`, `on`, present tense, `je voudrais`, `je vais` + infinitive for the future, and a handful of past chunks learned whole (`j'ai mangé`, `j'ai fini`). Use `vous` with strangers from the start; introduce `tu` in unit 8. Each conjugated form is its own lexicon entry and counts as a new word.
- **Engine invariants** (the build must fail if they break): every token used anywhere has a lexicon line; every `mix` sentence and every dialogue line uses only tokens already introduced by an item in that lesson or an earlier one; item keys are unique; single-word items that can be pictured have an emoji.
- **Natural, spoken, standard French of France.** What a waiter, a taxi driver or a friend would actually say. No textbook stiffness, no slang.
- Spanish glosses in neutral Spanish, understandable in Spain and Latin America.

**9. Identity.** New app name and logo text, `<title>`, manifest name, short name and description, theme colour if changed, new icons in the three existing sizes (192, 512, 512 maskable), new `localStorage` key and new service worker cache name so nothing collides with the original, rewritten `README.md` with the owner's own Pages URL.

## 2.4 Ask the owner once, before writing content

Ask these together in one message, in Spanish, each with your recommendation, then proceed. Do not ask anything else unless you are blocked.

1. **App name.** Offer three short options.
2. **Sound colours** on the French text as described in 2.3 point 2: keep (recommended) or plain text.
3. **Approximate pronunciation line** under the French: keep with Show/Hide (recommended) or drop.
4. **Which Spanish** for the interface: neutral with `tú` (recommended), or a specific country.
5. **Brand colour:** keep the original teal (recommended for "exactly the same") or pick another.

## 2.5 Suggested order of work

1. Engine pass on `app.js` with a 2-lesson stub course: language codes, token joining, punctuation, gender variants, `norm()`, sound-colour rendering, intro screen, every string in Spanish. Build and play it.
2. Add `check.mjs`, a small content validator for the invariants in 2.3 point 8, and call it from `build.mjs` so a broken course cannot be built.
3. Write the lexicon conventions, then the course unit by unit. Validate after each unit.
4. Identity: name, manifest, icons, storage key, cache name, README.
5. Full verification (2.6), then commit `src/` and the rebuilt `index.html` together.

## 2.6 Definition of done

Verify in a real headless browser at a phone viewport (about 390 × 844), not by reading the code:

- [ ] `node build.mjs` succeeds and the validator passes.
- [ ] Onboarding completes for both speaker choices; a gendered sentence shows the right form for each.
- [ ] Lesson 1 can be played to the completion screen; XP, streak and "next lesson" update.
- [ ] Each exercise type has been seen rendering and accepting a right and a wrong answer: `listen`, `pick`, `build`, `dictate`, `speak` (self-check path), `dialogue`.
- [ ] `build` tiles join correctly on screen for an elision and for a question (`J'ai…`, `… ?`).
- [ ] `norm()` unit-checked against accents, apostrophes, punctuation and digits.
- [ ] Practice tab: review, listen-and-repeat (Spanish prompt, French answer), speaking drill, dialogue replay.
- [ ] Words tab search matches with and without accents.
- [ ] Settings: every control works; backup code round-trips; reset works.
- [ ] No leftovers: no Thai characters and no English interface text anywhere in `src/` or `index.html` (search for the Thai Unicode range and for the original English strings), no "Phûut", no `th-TH`, no `en-US`.
- [ ] Light and dark themes both readable, including the five sound colours.
- [ ] Reloading the page offline still opens the app (service worker).
- [ ] A screenshot of home, a lesson step, the intro screen and Settings shown to the owner.

State plainly what you could not test in a headless browser: real voices, the microphone, and installing to a home screen. The owner tests those on a phone.

## 2.7 Publishing

Follow Part 1, steps 4 and 5. The app is served from the repository root of `main` by GitHub Pages, so `index.html` must be rebuilt and committed with every change. All paths in `sw.js` and the manifest are relative; keep them relative so the app works under `/repository-name/`. Bump the cache name in `sw.js` when icons or the manifest change.

## 2.8 After the first version

Give the owner a short test script for the phone (install, sound check, one lesson, microphone, airplane mode), then collect their notes and fix them in one pass. Ask them to have a French speaker read `src/content.js` once: it is plain text and takes about half an hour.
