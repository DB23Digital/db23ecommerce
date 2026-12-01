# DB23 website: agent instructions

The public marketing site for DB23 (https://db23.co.za), a Cape Town digital agency. React 19, Vite 7, Tailwind v4, React Router, react-helmet-async, framer-motion, with static site generation (SSG) prerendering. The README is the unmodified Vite template and says nothing about the project, so everything here comes from the code, `package.json` and the committed `.agent/feedback.md`. This repo is public: do not add internal client details, credentials, audit notes or pricing to it.

## Layout

- `src/` app code: `App.jsx`, `AppSSR.jsx`, `entry-server.jsx`, `main.jsx`, `components/`, `pages/`, `foldline/` (a self-contained engine with its own tests), `lib/`
- `prerender.mjs` lists the routes that are prerendered to static HTML at build time
- `content/blog/` blog post content
- `public/` static files copied as-is: `index.php`, `contact.php`, `robots.txt`, `sitemap.xml`, `llms.txt`, images, showcase SVGs under `public/assets/`
- `demo/` showcase demo sites
- `scripts/foldline-test.mjs` Foldline engine tests
- `cpanel-pack.ps1` build and packaging script for cPanel hosting
- `convert_images_webp.py` image conversion helper
- `.agent/` agent skill folders and `feedback.md` project notes

## Commands

- `npm run dev` (Vite dev server)
- `npm run build` (client build only; same as `build:client`)
- `npm run build:ssg` (client build, SSR build, then `prerender.mjs`; this is the production build)
- `npm run prerender` (only the prerender step)
- `npm run preview`
- `npm run lint` (`eslint .`)
- `npm run test:foldline`
- `npm run check` (`test:foldline` then `lint`)
- `.\cpanel-pack.ps1` (PowerShell; runs `build:ssg`, converts prerendered `index.html` files to `index.php`, produces `build.zip`)

## Checks before calling work done

Run `npm run check` and `npm run build:ssg`. There is no typecheck (plain JavaScript) and no general unit test suite; the only tests are the Foldline engine tests. For visible changes, also check at a phone-width viewport.

## Deploy

Hosting is cPanel with static files. The repo documents the packaging steps (`.agent/feedback.md`, `cpanel-pack.ps1`) but not the upload, so uploading is a production deploy: ask Deon before doing it. When building a package for cPanel, prefer `tar -czf build.tar.gz -C dist .` over a zip: cPanel's upload scanner has flagged zipped minified JS bundles as false positives. Before packaging, grep the built JS for `eval(`, `Function(`, `atob(` and `document.write` and confirm nothing looks planted. `build.zip` and `build.tar.gz` are git-ignored. [.agent/feedback.md]

## Repo rules

- New pages that should be indexed need an entry in the `routes` list in `prerender.mjs`, and matching `public/sitemap.xml` and meta. Routes without a prerendered folder are served by `public/index.php`, so check how `cpanel-pack.ps1` treats the homepage `index.php` before relying on it. [prerender.mjs, cpanel-pack.ps1]
- Form inputs must use at least 16px font size under 1024px wide, to stop iOS Safari zooming. Touch targets are at least 48px, and cursor-tracking effects are turned off for coarse pointers with `@media (pointer: coarse)`. [.agent/feedback.md]
- Links to the work section use the absolute URL `https://db23.co.za/#work-showcase` (nav in `HomePage.jsx` and `PageLayout.jsx`, header in `SelectedWork.jsx`). [.agent/feedback.md]
- Showcase cards in `SelectedWork.jsx` use programmatic SVGs in `public/assets/showcase/` on a unified 1200x760 canvas. [.agent/feedback.md]
- Form email is sent from PHP using a direct socket connection, not a mail library; keep the pages free of heavy dependencies. Do not put SMTP credentials or other secrets in the repo. [.agent/feedback.md]
- This is DB23's own site, so the client-site "Website by DB23" footer credit does not apply here.

## Owner defaults (DB23)

This repo is maintained by DB23 (Deon Botha, Cape Town). Agents running on Deon's
own machine also load his global profile. This section is for cloud runs (such as
Codex cloud) that can't see it. Anything earlier in this file that is specific to
this repo wins over this section.

- Locale: en-ZA, ZAR, DD/MM/YYYY, metric, +27 phone numbers.
- Mobile-first: assume a mid-range Android phone on a metered connection.
- The package manager follows the lockfile present. Don't add dependencies or new
  top-level folders unless the task asks for them.
- Secrets live in environment variables, never in code or committed files. If you
  find a literal key, stop and flag it.
- Spec first: if the task is ambiguous, ask one focused question rather than guess.
- Before calling work done, run the checks this repo has (listed above). If there
  are none, say what you couldn't verify instead of implying it passed.
- Mark anything you couldn't confirm. Never present an inference as fact.
- Client websites keep the footer credit "Website by DB23" linking to
  https://db23.co.za with rel="noopener". Never write "all rights reserved" for DB23.
- Design: unless the brand guide says otherwise, avoid generic-AI tells: cream or
  beige backgrounds, purple-to-blue gradients, glassmorphism, italic serif display
  headings, "01 —" section labels, monospace eyebrow labels, pill buttons
  everywhere, emoji as icons, a centred hero over three identical cards.
- Stop and ask before anything destructive or that leaves the repo: deleting data,
  force-push, production deploys, database migrations, sending messages.
- Finish every task by updating the repo's handoff file: the status or handoff
  file this document names above if there is one, otherwise HANDOFF.md in the repo
  root. Record what changed, decisions made, next steps, open questions for Deon.
