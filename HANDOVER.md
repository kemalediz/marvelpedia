# Handover: Marvelpedia

Written 26 December 2026 for whoever continues this project. This repository is
public, so keep names, keys and private details out of this file.

## What it is

A fan-made Marvel wiki with a 3D game inside the same site.

- **Wiki:** 106 characters, with search, Hero / Villain / Anti-Hero filters,
  sorting, a detail page per character and shareable links (`#/c/iron-man`).
- **Accounts:** optional sign-in, used only to save favourites. Without Firebase
  it uses local accounts kept in the browser.
- **Game (Play tab):** a generated open world with missions, villains and six
  heroes: Spider-Man, Iron Man, Hulk, Ghost Rider, Captain America and Thor.

## The version that counts

- Repo: `kemalediz/marvelpedia`, branch `main`.
- Last code change: `a2cea20` (pull request 6, 28 June 2026). Later commits up to
  this file change documentation only.
- No open pull requests or issues, and no unfinished code.
- The branch `claude/marvel-characters-wiki-06lwi7` has one commit that is not in
  `main`: an outdated checklist, `NEXT_STEPS.md`. It holds no code.

## Run and test

There is no build step. Plain HTML, CSS and JavaScript.

```bash
npm ci
python3 backend.py          # Windows: py -3 backend.py, then http://localhost:8000
npm run test:unit           # vitest, 61 tests, under a second
npm run test:e2e            # Playwright, 8 tests, about 30 seconds
```

- First time only: `npx playwright install chromium`.
- Playwright starts `python3 backend.py` itself, so `python3` must exist.
- On 26 December 2026 all 61 unit and 8 browser tests passed on Windows with
  Node 26 and Playwright 1.61.1. The tests cost nothing to run.
- GitHub Actions (`.github/workflows/ci.yml`) runs both suites on every push.
- The game loads three.js 0.160.0 from the jsDelivr CDN, so it needs internet.

## Where things are

| File | What it holds |
|---|---|
| `public/data.js`, `public/content.js` | Character data and the longer texts |
| `public/app.js` | Wiki: list, search, filters, detail pages, favourites |
| `public/auth.js`, `public/auth-local.js` | Sign-in, with Firebase or local |
| `public/game/core.js` | Game rules with no graphics, covered by the unit tests |
| `public/game/render.js` | three.js drawing, input, camera and effects |
| `public/game-data.js` | Invented countries, cities, villains and characters |

Put new game rules in `core.js` with a unit test first, and keep `render.js` for
drawing. `SESSION_NOTES.md` has more on the wiki, but it was written before the
game and still uses the old repo name. The rules example in `README.md` is also
out of date: `firestore.rules` is the correct one.

## What is live

**No live address is known.** `vercel.json` is ready (it serves `public/`), but
GitHub shows no deployments and the repo has no homepage set. A Vercel account was
not checked. Firebase Hosting files exist too, with placeholder values.

## Keys and accounts

None are needed to run, test or play, and the GitHub repo has no Actions secrets.
For later, if wanted:

- Vercel account, to publish the site.
- Firebase project, for real accounts and synced favourites. The names to fill in
  `public/firebase-config.js` are `apiKey`, `authDomain`, `projectId`,
  `storageBucket`, `messagingSenderId` and `appId`; also the project in `.firebaserc`.
  Before real use, limit who can write `characters` in `firestore.rules`.

## Decisions so far

Taken from the code and pull requests:

- Reading is open to everyone; signing in is only for favourites.
- Everything must work with no setup, so Firebase stays optional.
- Spider-Man zips toward the point you aim at. This replaced automatic swinging.
- Villains have different health and heroes hit differently, so nobody wins in one hit.
- A character whose picture is missing or fails to load shows initials instead.

The owner has not sent any requests or preferences since the project was picked up
again on 4 December 2026, so none are recorded here.

## Open work

Nothing has been requested. These ideas were offered to the owner, who has not
chosen yet:

1. More game: new heroes, more villains or more kinds of mission. (A score, a health
   bar, missions and villain fights were offered too, but the game already has them.)
2. Better Spider-Man swinging. (Flying for Iron Man was offered too, but he and Thor
   already fly.)
3. More characters or pictures in the wiki (81 of the 106 have a picture, loaded from
   jsDelivr).
4. Putting the site online.

**Next step:** ask the owner what to build first, then work in small tested steps.

## Running in the background

Nothing: no helpers, reminders, schedules or servers belong to this project.
