# Copilot / AI Agent Instructions — Soc Ops (my-awsome-bingo)

Purpose: brief, actionable guidance so an AI coding agent can be productive immediately.

Run & dev
- Node: target Node.js 22+.
- Install: `npm install`
- Dev server: `npm run dev` (Vite)
- Tests: `npm test` (Vitest, jsdom)
- Lint: `npm run lint` (ESLint)
- Build: `npm run build` (runs `tsc -b` then `vite build`)

Big picture
- Stack: React + TypeScript + Vite + Tailwind v4.
- UI is presentational; the hook `src/hooks/useBingoGame.ts` is the canonical source-of-truth for game state and persistence.
- Business logic lives under `src/utils/bingoLogic.ts` (exports `generateBoard`, `toggleSquare`, `checkBingo`, `getWinningSquareIds`).
- Static prompts are in `src/data/questions.ts` (and the `FREE_SPACE` constant).

Important patterns & conventions (code examples)
- Board shape: 5x5 grid (25 squares). Center index is `12` and is treated as a free, pre-marked space (see `generateBoard()` in `src/utils/bingoLogic.ts`).
- Persistence: hook persists to `localStorage` key `'bingo-game-state'` and uses a `STORAGE_VERSION = 1` plus a `validateStoredData()` guard — if you change the stored shape or schema, **bump `STORAGE_VERSION` and update `validateStoredData()`** to avoid corrupt loads.
- State updates after bingo use `queueMicrotask()` in the hook to schedule UI/modal changes; follow that async pattern when replicating side-effects.
- Tests: logic is unit-tested (see `src/utils/bingoLogic.test.ts`). Prefer adding focused unit tests in `src/utils/` for logic changes.

Files to inspect first
- `src/hooks/useBingoGame.ts` — single source of truth and persistence logic
- `src/utils/bingoLogic.ts` — core algorithms for board generation and bingo detection
- `src/data/questions.ts` — customize or add prompts here
- `src/components/*` — small presentational components (`BingoBoard.tsx`, `BingoSquare.tsx`, `GameScreen.tsx`, `StartScreen.tsx`)
- `vite.config.ts` — test setup and base path behavior (reads `VITE_REPO_NAME` env)

Testing & CI notes
- Tests run via Vitest configured in `vite.config.ts` (setup file: `src/test/setup.ts`).
- Use `npm test` to run the suite; tests run in `jsdom` and rely on the setup file.

Styling
- Tailwind v4 is used. The project includes `@tailwindcss/vite` plugin in `vite.config.ts`. Look in `index.css` and Tailwind config (if present) for custom tokens like `bg-accent` used in components.

PR & agent workflow guidance
- Small, focused changes: add tests for logic, bump `STORAGE_VERSION` when changing persisted schema, and update `copilot-instructions.md` / `README.md` if UX or storage changes affect usage.
- For UI/visual changes consult `.github/instructions/frontend-design.instructions.md` and `.github/instructions/tailwind-4.instructions.md` (present in repo) before sweeping style edits.

Do not assume
- Do not change persisted data shape without migration/bumping `STORAGE_VERSION`.
- Do not remove or rename `generateBoard`, `checkBingo`, or the `FREE_SPACE` constant without updating the hook and tests.

If you need more context
- I can run tests, lint, or update this file with examples extracted from specific functions. Ask which files you want me to run or to include example snippets.

---
Updated by AI agent: prefer concise PRs and include tests for behavior changes.
