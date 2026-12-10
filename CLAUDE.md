# DM Combat Console

React + Vite + Tailwind (v4) single-page app for running D&D combat. Originally generated on Replit, now maintained here. Live at https://dnd.jimix.online (GitHub Pages, repo `jimix49/dm-console`).

## Commands

- `npm run dev`: dev server on port 5173
- `npm run typecheck`: `tsc --noEmit`; run it before committing
- `npm run build`: production build into `dist/` (not tracked in git)

## Layout (`src/`)

- `pages/home.tsx`: the whole dashboard; wires the hooks to the components
- `hooks/use-encounter.ts`: combatants, turn order, persistence (localStorage; portraits `imageBase64` are not persisted to stay under quota)
- `hooks/use-glossary.ts`: saved creatures/players (localStorage)
- `hooks/use-dice.ts`: dice expression parsing and roll history
- `components/`: app components (`EnemyCard`, `PlayerCard`, `InitiativeTracker`, `DiceRoller`, `Glossary*`, `Header`)
- `components/ui/`: shadcn/ui primitives (generated; edit only when needed)
- `lib/types.ts`: `Enemy` (also used for players via `isPlayer`), `Encounter`, `RollResult`

Notifications use `sonner` (`import { toast } from 'sonner'`), mounted in `App.tsx`. The app is always dark (`.dark` wrapper in `App.tsx`).

## Deploying

Pushing to `main` deploys to production via `.github/workflows/deploy.yml`. PRs only typecheck and build. Always ask the user before pushing to `main`. The custom domain lives in GitHub Pages settings, not in `public/CNAME`.
