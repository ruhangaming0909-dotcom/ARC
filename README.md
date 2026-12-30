# ARC 2027

**Design Your Year. Execute Your Vision.**

A personal command centre for tasks, plans, goals, calendar, reminders and analytics. It is plain HTML, CSS and JavaScript with no packages, no account and no cloud service.

## Open it

Double-click `index.html`. That is all it needs.

Your data lives in the browser you use, on that device. Always open ARC in the same browser and keep the folder in the same place, because browsers may keep storage separately for each address.

**iPhone and iPad.** The layouts are ready, but iOS cannot run a folder of files from the Files app. ARC has to be served from a web address first (for example a private static host). Each device then has its own data; move it with Export and Import.

## Look after your data

- **Settings, Data, Export JSON** saves everything to one file. Do this now and then. Clearing website data in the browser removes ARC's records, and Safari can also clear storage for sites you have not used for a while.
- **Import JSON** checks the file first, then lets you merge or replace.
- **Restore points** are saved inside the browser once a day (last seven kept), and before every import, restore or erase.

## What to expect

- **Reminders only arrive while ARC is open.** Anything due while it was closed is waiting in the bell. Browser notifications work only where the browser grants permission to the page.
- **The assistant is a set of planning rules, not a language model.** It runs on the device, reads dates, times, frequency, topics and categories in English, and drafts plans. Nothing is saved until you press Approve.
- **Repeating tasks** create their next occurrence when you finish the current one. Repeating events are edited as a series; "Skip this one" removes a single date.

## How progress is worked out

- **Plan:** finished tasks and milestones, divided by all of them.
- **Goal:** each directly linked task and milestone is one part, and each linked plan is one part filled by its own progress. A task inside a linked plan is not counted twice.
- **Finished on time:** tasks with a due date in the period that were completed by that date, divided by those completed or overdue.

## Structure

```
index.html            page and script order
css/                  tokens (themes), base (shell), components, views, responsive
js/core/              utilities and dates, icons, dialogs and shared rows, charts
js/services/          settings, schema, db, recurrence, store, metrics, backup, reminders, nlp, ai
js/modules/           one file per screen, plus editors and search
js/app.js             start-up, navigation, routing
assets/               icons
server/               optional example for connecting a real AI provider
tests/                self-test, sample-data preview, device sizes
```

Scripts are ordinary files sharing one `ARC` object rather than ES modules, because browsers block modules on pages opened straight from Finder.

**Data flow:** screens call `ARC.store`, which validates with `ARC.schema`, writes to IndexedDB, updates memory only after the write succeeds, then announces a change so the screen redraws. Every number comes from `ARC.metrics`.

**Changing a record shape:** edit `SHAPES` in `js/services/schema.js`, raise `VERSION`, and add a function to `MIGRATIONS`. The same function upgrades saved data and old backup files.

## Connecting a real AI provider later

Nothing is connected today. ARC only knows how to talk to a small private server, and that server holds the key:

1. Copy `server/ai-gateway.example.mjs` and write `callProvider()` for the provider you choose. The expected reply is described in the file.
2. Start it with the key in its environment, never in a file inside this folder.
3. Enter its address in Settings, AI connection, and press Save and test. ARC shows "Connected" only after the server confirms a provider is set up.

ARC sends your request, category names, planning preferences and busy times for four weeks (no titles). Replies are treated as untrusted: they are checked field by field and shown as a draft.

## Tests

Open these in a browser. They use separate databases and never touch your data.

- `tests/run-tests.html` drives the real interface through 35 checks, reloads the page to prove data is kept, and shows the results.
- `tests/preview.html` opens ARC with sample data.
- `tests/devices.html` shows iPhone and iPad widths side by side.
