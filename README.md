# Soc Ops

Social Bingo game for in-person mixers. Find people who match the questions and get 5 in a row!

<!-- You can remove this message when updating the readme as part of the workshop -->
👉 **[Follow the Lab Guide](.lab/GUIDE.md)** for instructions on how to set up and customize the game.


## Prerequisites

- [Node.js 22](https://nodejs.org/) or higher

## Run

```bash
npm install
npm run dev
# Soc Ops

Social Bingo game for in-person mixers. Find people who match the questions and get 5 in a row!

👉 **[Follow the Lab Guide](.lab/GUIDE.md)** for instructions on how to set up and customize the game.

## Welcome Tour

- **Quick start:** Install dependencies and run the dev server:

	```bash
	npm install
	npm run dev
	```

- **Open:** http://localhost:5173/ to view the app.
- **Where to look:**
	- `src/components` — UI components (`BingoBoard.tsx`, `StartScreen.tsx`, `GameScreen.tsx`).
	- `src/utils/bingoLogic.ts` — core game logic and tests at `src/utils/bingoLogic.test.ts`.
	- `src/hooks/useBingoGame.ts` — game state and actions.
	- `src/data/questions.ts` — edit these to customize the bingo prompts.
- **Tests:** Run `npm test` (Vitest) to verify logic and behavior.

## Prerequisites

- Node.js 22 or higher

## Run

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```

Deploys automatically to GitHub Pages on push to `main`.
