# CC Study Website

Interactive study website for the **ISC2 CC (Certified in Cybersecurity)** exam.

## What's inside

- **5 domain sections** — concise notes + 25 practice questions each (125 total)
- **Flashcards** — 169 cards with 3D flip animation, shuffle, and domain filters
- **Quiz mode** — instant answer feedback with explanations, score summary
- **Glossary** — 144 terms with live search (debounced, so typing doesn't re-render the list on every keystroke; punctuation is ignored, so "access-control" and "tcp-ip" still find their terms; each word matches at a word start, so "cia" does not hit Social Engineering, and apostrophes fold away, so "users" finds "user's". The query is kept when you switch views and come back)
- **Case study** — 10-part JavaSip story mapped to security concepts
- **Quick study shortcuts** — the dashboard jumps straight into flashcards, quiz, glossary, or the JavaSip story
- **Light/dark mode toggle** (follows the device theme — including live OS
  dark-mode switches — until you pick one manually; the choice is remembered
  and syncs across open tabs) with React Bits-inspired animations

## Run it

Open `index.html` in any browser — it's a single self-contained file, works offline. (The page loads DM Sans / Manrope from Google Fonts when online; without a connection it silently falls back to system fonts.)

Or enable GitHub Pages: Settings → Pages → Deploy from branch → `main` → `/ (root)`.

Notes, the glossary and quiz results print cleanly (Ctrl/Cmd+P): the print stylesheet drops the app chrome, forces a light palette, and prints both faces of a flashcard.

## Keyboard shortcuts

In flashcards view:

- **← / →** — previous / next card
- **Space / Enter** — flip the current card

In quiz view:

- **1–4 / A–D** — answer the current question with that option (a hint under the options says so)

Shortcuts are ignored while typing in a text field (e.g. glossary search), a select, or an editable region, so typing never flips a card or answers a question by accident. Ctrl/Cmd/Alt combinations are left to the browser/OS (Ctrl+A still selects all), and holding Space — or a quiz answer key — acts once, not once per auto-repeat.

Pointer micro-interactions (magnetic buttons, spotlight cards) switch off when the device asks for reduced motion, same as the CSS animations.

## Quiz mode

Pick a domain to start a **25-question** session (questions can be shuffled).
The four options inside each question are shuffled every session too, so the
correct slot moves around instead of sitting on the same letter. Leaving
mid-question and coming back resumes exactly where you were — an answered
question stays locked in with its explanation and Next button. Each answer
locks in immediately and reveals the correct choice with an explanation; when
the session ends you get a score summary with your percentage, plus a review
list of every question — your pick, the correct answer where you missed, and
the explanation — so the results double as a study pass. The results also break your score down by question difficulty (Straightforward / Medium / Tricky). The closing message
depends on your score: **80%+** earns "Strong finish.", **60–79%** gets
"Good base. Keep sharpening.", and anything lower gets "Review, recall, retry."
Exiting a quiz returns you to where you started it — the domain's notes if you
came from a domain's Quiz tab, the quiz picker otherwise.

## Study progress

A session pill in the top bar tracks your session live (the desktop sidebar
holds the same progress as a card with a bar): every flipped flashcard
is counted as studied, and every answered quiz question bumps the question
count. The bar shows both together as a share of all 169 cards + 125
questions, so you always know how deep into a session you are.

## How it's built

- **Single self-contained `index.html`** — all study content (notes, 125 quiz
  questions, 169 flashcards, 144 glossary terms) lives in one embedded data
  block; there is no build step and no backend.
- **Vanilla JS + CSS custom properties** — views render from a tiny `state`
  object (`view` / `domain` / `domainTab` pick the panel; `show()` and
  `openDomain()` do the switching; `updateSession` repaints the session
  pill); theming is pure CSS variables with a manual light/dark override
  on top of the OS preference. The `theme-color` meta is updated on every
  toggle, so the browser chrome follows the manual choice instead of the OS
  preference. The theme choice is stored in `localStorage`
  (guarded, so private mode just falls back to the OS preference) and a
  stored choice is applied before first paint, so a light choice on a
  dark-OS device doesn't flash dark. A manual pick holds for the session
  even when saving it fails (private mode), so a later OS theme switch does
  not override it, and clearing site data in another tab resyncs open tabs
  back to the OS preference; the session progress still resets on reload, so
  each visit starts fresh.
- **Fonts degrade gracefully** — DM Sans / Manrope load from Google Fonts
  (preconnect + stylesheet link, so they fetch in parallel with parsing) when
  online and fall back to system fonts offline.
- **Shuffles are unbiased** — quiz questions, quiz options and flashcards share
  one Fisher-Yates `shuffle()` helper; the old random-comparator `sort()` did not
  produce uniform permutations.

## Content model

All study content lives in a `<script id="study-data" type="application/json">`
block at the top of the file, parsed once with `JSON.parse` — no fetch, so the
page stays fully offline. Shape:

- `domains` — 5 entries: `{id, name, notes, questions}`. `notes` is a markdown
  string rendered by the built-in `md()` helper; each domain holds 25
  `questions`. A notes heading's em-dash subtitle (e.g. `# Domain 1 — Study
  Notes`) is stripped at render, so the page shows just the title.
- `questions` — `{stem, options, answer, explanation, difficulty}`. `options`
  is a 4-item array; `answer` is its zero-based index; `difficulty` defaults to
  `"Practice"` when omitted.
- `flashcards` — 169 entries: `{domain, front, back}` (each front/back pair is unique — exact duplicates across domains were removed).
- `glossary` — 144 entries: `{term, definition}`. Definitions may use inline markdown (`**bold**`, `` `code` ``) rendered by the `inline()` helper, so a related term can be emphasised inside a definition.
- `case_study` — 10 entries: `{n, title, concept, body}` (the JavaSip story).

## Accessibility

- Full keyboard support in flashcards: **←/→** move between cards, **Space / Enter** flips
  the current card. Shortcuts pause while typing in a text field.
- Quiz questions can also be answered from the keyboard: **1–4 / A–D** picks that option.
- The glossary search field has a screen-reader-only label; decorative icons are
  hidden from assistive technology with `aria-hidden`, as are the decorative
  ambient/orb background divs.
- Quiz feedback is announced to screen readers through a persistent
  screen-reader-only status region, so answering a question reads out the
  "Correct" / "Not quite" verdict and the explanation itself. (The visible
  explanation box is `display: none` until it shows, and a live region that
  was hidden when its text changed is not reliably announced, so the box
  itself does not carry the announcement.)
- Flashcard filter chips expose their state with `aria-pressed`, the domain
  tabs use `aria-selected`, and the notes table of contents is a labelled
  landmark (`aria-label="On this page"`).
- Notes headings are focusable (`tabindex="-1"`), so a table-of-contents jump
  moves keyboard focus to the heading as well as scrolling to it; heading ids
  are unique across the page, with each markdown render carrying its own prefix.
- Domain tabs support **Left / Right arrow keys** (plus **Home / End**) to move
  focus between the Notes and Quiz tabs, with a roving tabindex so the tablist
  is a single Tab stop (manual activation: Enter, Space, or click still selects).
- Glossary searches announce their result through a persistent,
  screen-reader-only status element — the match count while typing, or
  "no terms match" — so results are never silently swapped under a
  screen-reader user.
- Switching views moves keyboard focus to the new view's heading, so keyboard
  and screen-reader users land on the content instead of staying on the nav button.
  Glossary is the exception: the search field takes focus on fine-pointer devices,
  so typing can start at once.
- Re-activating a domain's Notes tab keeps focus on the tab itself (the repaint
  destroys the button just used), and opening a domain on its Quiz tab leaves
  focus on the first question instead of pulling it back to the domain heading.
- The domain notes no longer repeat the domain name as a second h1 — the page
  header already names the domain — and names inside button-role elements
  (quiz picker, dashboard domain tiles, the flashcard term) are styled spans,
  not headings (a heading inside a button role is not exposed as a heading).
- The flashcard face turned away from the reader is hidden from assistive
  technology (`aria-hidden`) and the card exposes its flip state with
  `aria-pressed`, so a screen reader cannot read the definition before the
  flip defeats the recall the card exists for.
- Focus follows the content everywhere a repaint destroys the control just used:
  opening a domain focuses its heading; starting a quiz and moving to the next
  question focus the question heading; exiting a quiz focuses the picker heading;
  finishing a quiz focuses the results heading; and moving, filtering, or shuffling
  flashcards returns focus to the card itself.
- Keyboard focus is visible on every interactive control: buttons, nav, quiz
  options, chips, domain tabs, bottom nav, flashcard controls, quick-study and
  quiz-picker buttons, back links, and the focusable flashcard itself.
- `prefers-reduced-motion` disables all animations, and focus-visible outlines
  mark every interactive element for keyboard users.
- Windows forced-colors (high contrast) mode restates colour-only state —
  active chip/nav/tab, correct vs wrong quiz options, progress fills — with
  system colours and outline styles, so it stays visible when backgrounds
  and gradients are stripped.
