# vue-urban-style

Web interface for a clothing store. Built with Vue 3, TypeScript, and Vite.

## Architecture (Feature-Sliced Design)

The project follows [Feature-Sliced Design](https://feature-sliced.design/) (FSD). Code is organized into layers; higher layers may use lower layers, not the other way around.

- **app** — Entry point, routing config (`app/routes`), global styles, and root providers (e.g. Pinia).
- **pages** — Route-level screens; each page is a slice (e.g. `pages/home`). Pages compose widgets and features.
- **widgets** — Large self-contained UI blocks reused across pages (optional).
- **features** — User-facing actions and flows (e.g. cart, filters). May use entities and shared.
- **entities** — Domain models and their UI (e.g. product, user). May use shared only.
- **shared** — Reusable UI, API client, libs, and config with no business logic.

New code should be placed in the appropriate layer and imported via each slice’s public API where applicable.

## Setup and run

```bash
npm install
npm run dev
```

## Scripts

| Command    | Description              |
| ---------- | ------------------------ |
| `npm run dev`     | Start dev server         |
| `npm run build`   | Type-check and production build |
| `npm run preview` | Preview production build |
| `npm run format`  | Format code with Prettier |
