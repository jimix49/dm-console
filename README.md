# DM Combat Console

A combat dashboard for dungeon masters: enemy and player cards (HP, AC, conditions, death saves), initiative order, a dice roller and a glossary of saved creatures. Live at **https://dnd.jimix.online**.

Everything is stored in the browser (localStorage); use Export / Import in the header to move a battle and glossary between devices.

## Development

Needs Node 20.19+ and npm.

```bash
npm install
npm run dev        # http://localhost:5173 (also reachable from other devices on your network)
npm run typecheck
npm run build      # outputs to dist/
npm run serve      # preview the production build
```

## Deployment

Pushing to `main` runs `.github/workflows/deploy.yml`, which typechecks, builds and publishes `dist/` to GitHub Pages. Pull requests run the same checks but do not deploy.

The custom domain is set in the repo's **Settings → Pages → Custom domain** (`dnd.jimix.online`). `public/CNAME` mirrors it but GitHub ignores it for workflow deploys, so change the domain in Settings.
