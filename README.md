# Moral Journey

**A five-day narrative game about human choices**  
University team project · TypeScript · React · TanStack Start · Vite

[Play in the browser](https://moral-path-play.vercel.app/)

You play an android learning how people make difficult decisions. Each day introduces a different theme: empathy, responsibility, honesty, fairness and courage. Explore a district, investigate a situation and decide how to respond.

## How to play

1. Choose English or Macedonian and start a new game.
2. Open the **Field Manual** for controls and the meaning of the on-screen symbols.
3. Explore locations and investigate encounters before making a choice.
4. Review the day's feedback and see how your decisions affect your progress.

Progress is kept in the browser’s local storage. Use the same browser profile to resume a run. Clearing site data removes the saved game.

## Run locally

With Node.js and npm installed:

```sh
git clone https://github.com/NikTheSok/moral-path-play.git
cd moral-path-play
npm install
npm run dev
```

Open the address printed by Vite. Run `npm run lint` to check the code and `npm run build` to build the application.

## Where the game logic lives

| File | Responsibility |
| --- | --- |
| [Game.tsx](src/components/game/Game.tsx) | Switches between the menu, instructions, cutscenes and gameplay. |
| [scenarios.ts](src/game/scenarios.ts) | Defines the five days, locations and narrative encounters. |
| [investigation.ts](src/game/investigation.ts) | Defines the investigation stages and their outcomes. |
| [progression.ts](src/game/progression.ts) | Calculates experience and rank and provides daily insights. |
| [useGameState.ts](src/game/useGameState.ts) | Tracks choices, transitions and saved progress. |
| [i18n.tsx](src/game/i18n.tsx) | Handles English and Macedonian language selection. |

## Check a change

After editing an encounter, play through it in both languages. Reload after a save, resume the run and compare the current day and progress with the state before the reload.

This repository is called `moral-path-play`. The game uses **Moral Journey** as its title.
