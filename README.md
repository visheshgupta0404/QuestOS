# QuestOS

**Play the game. Clear the chaos.** QuestOS turns inbox and file clutter into 60-second quests. You make quick choices in a game, review the exact plan, approve it, and QuestOS does the work, with verified results and one-click undo.

[![CI](https://github.com/visheshgupta0404/QuestOS/actions/workflows/ci.yml/badge.svg)](https://github.com/visheshgupta0404/QuestOS/actions/workflows/ci.yml)
![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)

**[▶ Try the live demo](https://questos-eight-chi.vercel.app)**: no sign-up needed. It uses sample inbox data, and File Forest works on your real files, locally in your browser.

![QuestOS landing page](docs/screenshots/landing-desktop.png)

Built solo for the PromptWars × OUTLIER ’26 hackathon.

## What it does

| Realm | What happens |
|-------|--------------|
| **Inbox Kingdom** | Finds old promotional emails in Gmail. You sort them in a 60-second sprint (archive, label or keep), review the plan, approve it, and QuestOS applies it through the Gmail API. Every action is verified and can be undone. |
| **File Forest** | Pick a folder of files. QuestOS finds exact duplicates (SHA-256), sorts files by type and gives you an organised ZIP with a manifest. Everything runs in your browser and your original files never change. |
| **Dashboard** | XP, levels and achievements, earned only from verified results. |

![QuestOS dashboard](docs/screenshots/dashboard-desktop.png)

## Engineering highlights

- **Human approval before any change.** AI and heuristics only *suggest*. Nothing touches Gmail until you approve the exact plan. Deleting or trashing mail is not possible by design.
- **Verified, reversible actions.** Each Gmail change is re-read to confirm it happened, recorded in a durable receipt, and can be undone. Undo restores only what QuestOS changed.
- **Safe under failure and retries.** Atomic plan claiming and unique receipts prevent duplicate execution. Interrupted runs can be recovered.
- **Privacy by design.** The AI (Google Gemini) only receives anonymous counts, never email content, senders or file names. File processing never leaves the browser.
- **Secure auth.** Google OAuth with PKCE. Tokens live in an encrypted HttpOnly session cookie, never in the browser's storage or the database. Every database query is scoped to the signed-in user.
- **Game feel.** Phaser 3 game board, Framer Motion animations, keyboard controls, responsive on mobile.

## Tech stack

**Frontend:** Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS, Phaser 3, Framer Motion
**Backend:** Next.js API routes, Gmail API, Google OAuth (PKCE), iron-session, Zod
**Data:** Supabase Postgres with row-level security, or local SQLite
**AI:** Google Gemini (optional, for quest stories only)
**Quality:** 34 unit tests, Playwright end-to-end tests, ESLint, CI on every push, deployed on Vercel

## Run it locally

Requires Node.js 24.

```bash
npm ci
npm run setup   # creates .env.local with a random session secret
npm run dev
```

Open http://localhost:3000. Demo mode and File Forest work with no API keys. To connect real Gmail, follow [docs/SETUP.md](docs/SETUP.md).

## Tests

```bash
npm test             # unit tests
npm run typecheck
npm run test:e2e     # Playwright browser tests
```

CI runs lint, type checks, unit tests, browser tests and a production build on every push.

## More detail

- [Setup, security model and deployment](docs/SETUP.md)
- [Demo walkthrough](docs/DEMO.md)
- [Verification record](docs/VERIFICATION.md)
- [Technical audit](docs/TECHNICAL-AUDIT.md)
- [Hackathon submission kit](docs/SUBMISSION-KIT.md) and [pitch deck](submission/QuestOS-Pitch.pptx)

## Current limits

The hosted demo uses sample inbox data. Live Gmail works locally with your own Google credentials; hosting it publicly needs Google's restricted-scope verification.
