# IMX English Hub

IMX English Hub is a focused, installable English study app for vocabulary, idioms, presentation topics, quizzes, speaking practice, and progress tracking.

The interface uses a responsive Midnight Studio theme and stores personal changes in the browser.

## Features

- **Vocabulary library** with search, category filters, tags, notes, favorites, sharing, and edit/delete controls
- **Idioms** with meanings, examples, usage notes, and practice questions
- **Presentation topics** linked to related vocabulary and idioms
- **Topic practice** for vocabulary review, timed exams, speaking, and writing
- **Exam modes** for flashcards, reverse cards, typing, multiple choice, cloze, and listening
- **Speaking practice** with lesson prompts and speech-recognition support where the browser allows it
- **Progress tracking** for streaks, activity, goals, weekly statistics, and weak words
- **Data tools** for CSV vocabulary imports and JSON backup export/import
- **Local-first storage** with custom edits, favorites, progress, and deletions stored in `localStorage`
- **PWA support** for installation and offline use
- **Pronunciation** through browser speech support and online text-to-speech fallbacks

## Tech stack

- React 19
- TypeScript
- Vite 6
- Vite PWA plugin
- Lucide React

## Run locally

Use Node.js and npm:

```bash
npm install
npm run dev
```

Vite prints the local development URL, typically `http://localhost:5173`.

### Production build

```bash
npm run build
npm run preview
```

The production output is written to `dist/`.

### Validate library content

```bash
npm run validate:content
```

The validator checks the built-in vocabulary, topics, and idioms for missing fields, duplicates, invalid categories, and broken references.

## Project structure

```text
index.html
vite.config.ts
public/
  IMX-logo.png
scripts/
  validate-library.ts
src/
  App.tsx                 # page routing and app-level providers
  main.tsx                # React bootstrap
  styles.css              # shared style entry point
  components/             # cards, navigation, modals, and layout
  data/                   # built-in vocabulary, idioms, topics, and categories
  lib/                    # storage, speech, sharing, cloze, and quiz helpers
  pages/                  # app pages
  state/                  # library, quiz, shell, and template state
  styles/                 # layout and feature-specific CSS
  types/                  # shared TypeScript models
```

## Add or edit content

Permanent built-in content lives in:

- `src/data/vocabulary.ts`
- `src/data/idioms.ts`
- `src/data/topics.ts`
- `src/data/categories.ts`

You can also add and edit words, idioms, and topics from the app. Personal changes and backups are stored separately from the source content.

## Import and export

- **CSV import:** choose a CSV with `word`, `meaning`, `category`, and `sentence` columns. A header row is optional.
- **JSON backup:** exports custom and deleted library items, favorites, and quiz progress.
- **JSON import:** merge with existing local data or replace the custom local library.
- **Restore:** restore built-in words, topics, and idioms without removing custom items.

When moving to another browser or device, export a JSON backup before changing or clearing browser data.

## PWA updates

The app is configured as a prompt-to-update PWA. If an installed phone app appears stuck on an older version, open **Data → Clear cache & reload** to unregister the service worker, clear caches, and reload.
