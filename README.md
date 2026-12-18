# epiTrello

A Trello-style project board, front and back end in one Nuxt 3 app: workspaces, boards, lists and drag-and-drop cards, with members, roles, labels, assignees and an admin area.
Built solo for an Epitech professional-work project (B-PRO-500, 2024–2025).

## Features

- **Boards**: workspaces → boards → lists → cards, reordered by drag and drop (vuedraggable), with labels and assignees on each card.
- **Teams**: invite members to a workspace or a board, with per-member roles.
- **Accounts**: email + password sign-up (bcrypt, JWT in a cookie) or Google sign-in (OAuth 2), route guards for signed-in / signed-out / admin pages.
- **Admin**: manage users and their workspaces, usage statistics page.
- Light / dark mode, i18n-ready (English).

## Stack

| Layer | Tech |
| --- | --- |
| Front end | Nuxt 3, Vue 3, TypeScript, Pinia, Tailwind CSS, VeeValidate + Yup |
| Back end | Nuxt server routes (REST, 54 endpoints under `server/api/`) |
| Data | SQLite (schema in `public/schema.sql`, created on first request) |
| Auth | bcrypt, jsonwebtoken, Google OAuth 2 |
| CI | GitHub Actions: install + production build on each push |

## Run it

```bash
npm install
npm run dev            # http://localhost:3000
```

The SQLite file (`database.db`, or `$DB_NAME.db`) is created at the project root on the first request.
Google sign-in is optional and reads `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_REDIRECT_URI`, `GOOGLE_AUTH_URI` and `GOOGLE_TOKEN_URI` from the environment.

Production build:

```bash
npm run build && npm run preview
```

A Nix flake (`flake.nix`) provides the dev shell.

## Project layout

```
pages/        user and admin pages (file-based routes)
components/   board, list, card, forms, navigation
server/api/   REST endpoints: auth, users, workspaces, boards, lists, cards, labels, members
middleware/   route guards (auth, admin)
public/       schema.sql and static assets
```

## Licence

Part of the [Epitech](https://www.epitech.eu/) five-year programme.
