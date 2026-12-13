# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A reader for Innowise training courses (Back End A1/B1, Automation QA), built with TanStack Start (SSR, React 19), TanStack Router and Query, Tailwind CSS v4 and shadcn/ui. There is no database or external API. The course Markdown in `courses-content/` is bundled into the app at build time, and learner state is kept in the browser. Content and the default UI language are Russian, and some courses also have an English version.

## Commands

The README uses npm. `bun.lock` and `bunfig.toml`, from the Lovable scaffold, are committed too.

```sh
npm run dev                                  # dev server
npm run build                                # production build (build:dev = development mode); npm run preview serves it
npm run lint                                 # ESLint; Prettier runs as a lint rule, so formatting issues in code files fail lint
npm run format                               # prettier --write .
npm test                                     # Vitest, single run (jsdom); npm run test:watch to watch
npx vitest run src/lib/courses/links.test.ts # one file
npx vitest run -t "resolveLink"              # tests whose name matches
npx tsc                                      # typecheck; no script, lint or build step runs it (tsconfig sets noEmit)
```

- Tests match `src/**/*.{test,spec}.{ts,tsx}`, and the setup file is `src/test/setup.ts`. `vitest.config.ts` is separate from the app's Vite config. It loads React and the content plugin, so `virtual:courses-content` resolves, but it has no TanStack Start or router plugins. That is why `src/test/app-routing.test.tsx` only matches routes and never runs loaders.
- TypeScript has `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes` and `noPropertyAccessFromIndexSignature` turned on. Because of this, `arr[i]` is `T | undefined`, optional props are passed with conditional spreads (`{...(hash ? { hash } : {})}`), and index signatures are read with brackets (`env["COURSES_DIR"]`).

## Architecture

**Content pipeline.** `courses.plugin.ts` is a Vite plugin. It walks `COURSES_DIR` (default `courses-content`, set in `.env`) for `config.json` files and reads every Markdown file they reference. It exports `locales`, `sections` and `courses` from the virtual module `virtual:courses-content` (types are in `src/lib/courses/virtual.d.ts` and `types.ts`). Nothing reads the filesystem at runtime, so the server can run on edge runtimes (nitro, with Cloudflare as the default target). In dev, any change under the content folder triggers a full page reload. Content errors such as invalid JSON or a missing file don't fail the build. They are logged as `[courses] …` warnings and the page shows placeholder text, so check the console after editing content.

**Data flow.** Only `src/lib/courses/courses.functions.ts` imports the virtual module, and only inside server-function handlers (`getCatalog`, `getCourse`, `listLocales`, `readLocale`). This keeps the course Markdown out of the client bundle. The file exposes these through query-option factories (`catalogQuery`, `courseQuery`, `localesQuery`). Route loaders call `queryClient.ensureQueryData(...)`, and components read the same query with `useSuspenseQuery`. The `/courses/$courseId` layout (`routes/courses.$courseId.tsx`) loads the whole course once, including every lesson's Markdown. It shares the course and the progress state through `CourseContext` (`useCourse()`). Child route loaders read the cached query only to throw `notFound()` and to set `head` titles.

**Links between lessons.** `getCourse` also returns a `linkIndex`, which maps every content-relative `.md` path in the current locale to its lesson or module route. `components/markdown/Markdown.tsx` resolves Markdown links through it (`lib/courses/links.ts`), so lessons link to each other by relative file path. A link that doesn't resolve gets the `broken-link` class.

**Routing.** Routing is file-based, with flat dot-separated file names (conventions are in `src/routes/README.md`). The router plugin regenerates `src/routeTree.gen.ts` under `vite dev` and `vite build`, but not under Vitest. Never edit it by hand, and run dev or build after adding or renaming a route.

**Locale and learner state.**

- The available locales are the language folders found in the content. The server picks the locale from the `locale` cookie with `pickLocale`: the requested language, then `ru`, then the first one found. The user's choice is stored in localStorage (`app-settings`, `src/lib/settings.ts`) and copied to the cookie. When the two differ, `__root.tsx` invalidates the router.
- UI strings are the typed `ru` and `en` `Messages` objects in `src/lib/i18n.ts`. A new key must be added to both.
- State that must appear in the SSR output lives in cookies, read with `createIsomorphicFn` (`getCookie` on the server, `document.cookie` on the client). These are `locale`, `last_lessons` (the "continue learning" card) and `sidebar_state`. State kept only in localStorage is read in effects after mount, so it is empty during SSR. That covers lesson progress (`course-progress:<courseId>`), settings and `scroll-positions`.

**Server entry.** `src/server.ts` is wired in by `tanstackStart.server.entry: "server"` in `vite.config.ts`. It wraps Start's handler and replaces 500 responses that h3 swallowed with the HTML page from `lib/error-page.ts`, recovering the original error through `lib/error-capture.ts`. `src/start.ts` registers the error middleware and the CSRF middleware for server functions. Defining `start.ts` turns off Start's default CSRF protection, so keep that middleware registered.

## Course content (`courses-content/`)

- **Layout.** Content follows `<section>/<course path>/<lang>/config.json`, for example `backend/A/1/ru/config.json`.
  - A section folder has a `config.json` without `modules`, with `title`, `description` and `order`.
  - A course `config.json` needs `modules`. Each module has `title`, an optional `id`, an optional landing `page` and `lessons: [{ file, id?, title? }]`. The course may also have top-level `lessons`, shown before the modules.
  - A course config that isn't inside a two-letter language folder is skipped.
- **IDs.** IDs appear in URLs and in browser state.
  - Course: the path within the section, slugified, with the language folder dropped (`backend/A/1/ru` → `a-1`). An `id` in the config overrides it.
  - Module: its `id`, or else its slugified `title`.
  - Lesson: its `id`, or else its slugified file name (`0.1 Базы данных.md` → `0-1-базы-данных`; Cyrillic is kept).
- **Keeping IDs stable.** Progress and the `last_lessons` cookie are keyed by course ID and lesson ID, with no locale. Keep lesson file names and IDs the same in every language folder of a course. The `en` folders keep the Russian file names, which also keeps relative links working. When you rename a lesson file, or a module that has no `id`, pin the old ID with `"id"` in every language's `config.json`. A1 already does this (`"id": "1-0-регистрация"`). Otherwise URLs and saved progress break.
- **Numbers and titles.** A lesson's number comes from its file-name prefix (`1.1.0 …`), or else `<module>.<lesson>`. Its title is the config `title`, or else the first `# ` heading, or else the file name.
- **Module pages.** The first paragraph of a module `page` becomes the module's summary on the course page. If the page's first image is an SVG under `public/`, that SVG's `<circle fill>` colour becomes the module's badge colour.
- **Markdown.**
  - Link to another lesson by its relative `.md` path, writing spaces as `%20`.
  - An image `src` that contains `public/` is served from the site root (`…/public/a1-module-badges/x.svg` → `/a1-module-badges/x.svg`).
  - Give every code fence a language. Highlighting doesn't auto-detect languages, and a `mermaid` fence renders as a diagram.
  - Headings get slug IDs, and `#anchor` links from other lessons depend on them.

## Working on C1 (`courses-content/backend/C/1/en/`)

- The authoring rules live in `0.0 Course plan.md` (§6 Day page anatomy, §14 Authoring guide), and `0.0 Day specs.md` holds each day's content. Read both before changing a C1 page, and keep page, spec and plan in agreement in the same change.
- When the course owner suggests a change, give your honest take first, including disagreement and why, and wait for a go-ahead. Then change only what was asked: no extra rules, rewrites or "while I'm here" edits. If the request is ambiguous, ask instead of guessing.

## Gotchas

- `vite.config.ts` uses `@lovable.dev/vite-tanstack-config`. It already adds TanStack Start, React, Tailwind, tsconfig paths, nitro, the `@` → `src` alias and more. Don't add those plugins again, because duplicates break the app. Pass extra Vite config through `defineConfig({ vite: { … } })`.
- ESLint forbids importing `server-only`, which is a Next.js package. Name the module `*.server.ts` or use `@tanstack/react-start/server-only` instead.
- Tailwind v4 is configured in CSS, in `src/styles.css`. Colours are oklch variables in `:root` and `.dark`, registered in `@theme inline`, and the file requires all colours to be oklch. Lesson typography is defined there too, in `.lesson-prose` and `.code-block`. The shadcn/ui (new-york) components are in `src/components/ui`.
- `CHANGELOG.md` is a changelog for users, written in Russian, newest first. Each entry is `## YYYY-MM-DD — <title>` followed by a short paragraph.
