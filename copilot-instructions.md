# Workspace Instructions (COPILOT)

## Development Checklist
- [ ] Install: `npm install`
- [ ] Lint: `npm run lint`
- [ ] Build: `npm run build`
- [ ] Test: `npm test`
- [ ] Run dev: `npm run dev`

## Project Overview

This repo is a lightweight React + TypeScript Bingo game used for workshop/demo purposes. Key folders:

- `src/` – application source (components, hooks, utils, data)
- `public/` – static assets
- `.github/` – agent prompts, instructions and CI workflows

Core files to inspect when onboarding an agent:

- `src/components/StartScreen.tsx` – landing UI
- `src/hooks/useBingoGame.ts` – game state and logic
- `src/utils/bingoLogic.ts` – game logic and tests

## How to run locally

1. Install dependencies: `npm install`
2. Start dev server: `npm run dev`
3. Open browser at the Vite dev URL printed by the server

## Dev Rules and Notes

- Keep commits small and frequent.
- Use `npm run lint` before committing; CI will run lint and tests.
- When adding UI/design rules, update this file and the `.github/instructions` files.

## Design & Tailwind Guidance

See the repository guidance for frontend and Tailwind v4
instructions which agents should consult before making stylistic changes:

- Frontend design guidance: `.github/instructions/frontend-design.instructions.md`
- Tailwind v4 notes: `.github/instructions/tailwind-4.instructions.md`

If you're modifying styles or themes, add a short Design section at the
top of your PR describing intent and accessibility considerations.

## Agent workflows

- The `.github/prompts/setup.prompt.md` file contains the `/setup` prompt
  used to bootstrap environment checks and agent-guided installs.
- Use Plan mode for larger redesigns and TDD agents for new features.

---

If you'd like, I can also:

- Add a small `lint` script if missing and auto-fixable rules,
- Create a `design-guide.md` with explicit colors and typography,
- Run the test suite now and report results.
