# Mentor's Mark

Comprehensive mentor/education dashboard built with Next.js (App Router), React, Tailwind CSS, and a modular component library. This repository provides a starter/boilerplate for building a role-based mentor/student/parent/teacher interface with reusable UI components, theme support, and a small demo API.

---

## Quick overview

- Framework: Next.js (App Router)
- UI styling: Tailwind CSS (+ tailwindcss-animate, tailwind-merge)
- Component primitives: Radix UI components and a local `ui/` component library
- React version: 19
- TypeScript-ready (types and config present)
- Pattern: App directory (`app/`) routes, server and client components, and a component-first `components/` and `ui/` folder for shared pieces

This project is organized to make it easy to prototype education-focused dashboards with role-specific pages (admin, parent, student, teacher) and a reusable set of components.

## Core features

- App router structure: pages/routes are defined under `app/`, including role-specific routes (`admin`, `parent`, `student`, `teacher`) and a small API route under `app/api/demo/route.ts`.
- Theming: `components/theme-provider.tsx` and `components/theme-toggle.tsx` provide dark/light theme support via `next-themes`.
- UI primitives: a full `ui/` folder with many pre-wired components (buttons, dialog, popover, table, form helpers, toasts, calendar, chart wrapper and more) built using Radix primitives + Tailwind utility classes.
- Hooks: `hooks/use-mobile.tsx` and `hooks/use-toast.ts` provide common UI utilities.
- Forms & validation: `react-hook-form`, `@hookform/resolvers`, and `zod` are present for building validated forms.
- Notifications: `sonner` is included for toast-style notifications.
- Charts & date helpers: `recharts` and `date-fns` are available for small analytics components.
- Accessibility-first: Radix components and semantic HTML are used to improve keyboard & screen reader support.

## Important files & folders

- `app/` — Next.js App Router pages and layout
  - `app/layout.tsx` - Root layout for the app
  - `app/page.tsx` - Root landing page
  - `app/admin/page.tsx` - Admin dashboard page
  - `app/parent/page.tsx`, `app/student/page.tsx`, `app/teacher/page.tsx` — role pages
  - `app/api/demo/route.ts` — example API route

- `components/` — high-level, app-specific components
  - `theme-provider.tsx` — theme handling wrapper
  - `theme-toggle.tsx` — UI to switch themes
  - `layout/navbar.tsx` — navigation bar used by layouts

- `ui/` — design-system-style, reusable UI components (Radix + Tailwind)
  - Many components: `button.tsx`, `dialog.tsx`, `toast.tsx`, `table.tsx`, `input.tsx`, `select.tsx`, `calendar.tsx`, `chart.tsx`, etc.

- `hooks/` — custom React hooks used across the app
  - `use-mobile.tsx` — responsive/mobile utilities
  - `use-toast.ts` — unified toast API wrapper

- `lib/` — light utilities & data helpers
  - `auth.ts`, `data.ts`, `utils.ts`

- `public/` — static assets
- `styles/` — global styles (Tailwind entry)

## Package & dependencies (high-level)

See `package.json` for full versions. Highlights:

- next 15.x (App Router)
- react 19 / react-dom 19
- tailwindcss + postcss + tailwind plugins
- @radix-ui/* primitives used across the `ui/` components
- react-hook-form, zod, @hookform/resolvers for robust form handling
- sonner for notifications, recharts for charts, date-fns for date handling

Engine requirement:

- Node >= 18

Dev tooling:

- TypeScript, Tailwind, PostCSS. Project includes `tsconfig.json` and TypeScript dev dependencies.

## Scripts

From `package.json`:

- `dev` — Run the Next.js development server (hot reload)
- `build` — Build the Next.js app for production
- `start` — Start the Next.js production server after build
- `lint` — Run Next's linting (ESLint)

Example (PowerShell) dev run:

```powershell
# install dependencies (pnpm is recommended if you use the lockfile)
npm install

# start dev server
npm run dev
```

If you prefer pnpm (recommended given `pnpm-lock.yaml` exists):

```powershell
pnpm install
pnpm dev
```

## How the app is structured (conceptual contract)

- Inputs: HTTP requests via Next.js routes, user actions through UI components
- Outputs: Server-rendered pages (SSR/SSG where applicable), client-side interactivity via React, and small API JSON responses via `app/api/*`
- Error modes: client validation errors (forms), server errors from API routes. Use toast notifications and form error displays to show issues.

Edge cases and notes:

- Empty data states: UI components should show skeletons or empty state messages (see `ui/skeleton.tsx`).
- Large lists/tables: Consider virtualization for very large datasets.
- Auth/permissions: No auth system included by default — integrate your preferred provider (NextAuth, Clerk, custom JWT) and gate role routes accordingly.

## Adding new pages & components

- Pages: add folders under `app/` for new routes (use `page.tsx`, `layout.tsx` files per Next App Router conventions).
- Components: add to `ui/` for reusable primitives; keep app-specific wrappers in `components/`.

## Deployment

- Vercel works out-of-the-box with Next.js. Make sure your Node version matches the `engines` field or configure the platform accordingly.
- If deploying to other platforms, set NODE_ENV=production and run `npm run build` then `npm start` (or let the platform handle `next start`).

## Testing & Linting

- Linting: `npm run lint` (project includes Next's default lint setup). Add `eslint` rules or test frameworks as needed.
- Tests: No tests are present yet. Recommended additions:
  - Unit tests with Vitest or Jest + React Testing Library
  - Integration tests with Playwright for critical flows (login, role pages, form submissions)

## Security & environment

- No secrets or env files are included. Use `.env.local` for local secrets and add it to `.gitignore`.

## Recommended next steps / low-risk improvements (proactive extras)

1. Add a short CONTRIBUTING.md and CODE_OF_CONDUCT.md.
2. Add basic unit tests for critical UI components and one API route.
3. Wire in a basic auth provider and gate role routes.
4. Add metadata (name, author, repository, license) to `package.json`.

## Troubleshooting

- If the dev server fails to start:
  - Confirm Node.js >= 18 is installed: `node -v`
  - Delete `node_modules` and lockfile and reinstall (if switching package managers be consistent):

```powershell
rm -r node_modules
npm install
npm run dev
```

- If Tailwind classes don't apply: ensure `styles/globals.css` imports Tailwind base/components/utilities and `tailwind.config.ts` has the correct `content` globs (the project already includes `tailwind.config.ts`).

## Where to look in the code for common tasks

- Add a new UI component: `ui/` folder, follow existing patterns and Tailwind utility classes
- Add theme options: `components/theme-provider.tsx`
- Add a new app route: `app/<route>/page.tsx`
- Small API endpoint: `app/api/<name>/route.ts`

## Contributing

If you'd like help expanding this project, open issues or PRs. Suggested workflow:

1. Fork and branch from `main`.
2. Add changes and include tests if applicable.
3. Open a PR with a short description and link to related issue.

## License

No license was found in the repository. Add a `LICENSE` file (MIT/Apache/etc.) to make intent explicit.

---

If you'd like, I can also:
- Add a minimal `CONTRIBUTING.md` and `LICENSE` (e.g., MIT).
- Create a small example test suite and CI workflow.
- Wire a basic auth example (NextAuth) and protect the role pages.

Tell me which of the extras you'd like and I'll add them.
