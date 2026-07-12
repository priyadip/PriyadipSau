# priyadipsau.in

Personal site rebuild — typography-driven, calm, content-first. Astro,
TypeScript (strict), Tailwind v4, MDX for research/project writeups, React
reserved for the one interactive demo. Shares fonts and accent color with
[blog.priyadipsau.in](https://github.com/priyadip/blog-priyadipsau) (a
separate repo — no shared code, just a matching design system).

**Status**: in progress. Live site still serves the old template until this
is verified and cut over. Building on the `rebuild` branch.

## Commands

| Command        | Action                               |
| :------------- | :----------------------------------- |
| `pnpm install` | Install dependencies                 |
| `pnpm dev`     | Local dev server at `localhost:4321` |
| `pnpm build`   | Build to `./dist/`                   |
| `pnpm preview` | Preview the production build locally |
| `pnpm check`   | Typecheck (`astro check`)            |
| `pnpm lint`    | ESLint                               |
| `pnpm format`  | Prettier, write mode                 |

## Pages

- `/about` — done, real content
- `/` — redirects to `/about` until Home has real positioning copy
- Research, Projects, Writing, the interactive demo — not built yet
