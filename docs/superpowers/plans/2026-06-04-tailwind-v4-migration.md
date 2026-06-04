# Tailwind v4 Migration + Package Updates Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Migrate from Tailwind CSS v3 (PostCSS) to Tailwind CSS v4 (Vite plugin) and apply all safe package updates.

**Architecture:** Safe semver updates are applied via `npm update`. Tailwind v4 replaces the PostCSS pipeline with a Vite plugin; the custom theme moves from `tailwind.config.mjs` into a `@theme {}` block in `global.css`. No source file changes are required — utility class names are identical in v4.

**Tech Stack:** Node/npm, Astro 6, Tailwind CSS 4, `@tailwindcss/vite`

---

### Task 1: Apply safe package updates

**Files:**
- Modify: `package-lock.json` (auto-updated by npm)

- [ ] **Step 1: Run npm update**

```bash
npm update
```

Expected: npm resolves and installs updated versions within existing semver ranges. No errors. Key packages that update: `astro` → 6.4.4, `@astrojs/cloudflare` → 13.6.1, `@astrojs/react` → 5.0.7, `@cloudflare/workers-types` → 4.20260604.1, `vitest` → 4.1.8, `wrangler` → 4.98.0.

- [ ] **Step 2: Verify the test suite still passes**

```bash
npm test
```

Expected: all tests pass (same result as before the update).

- [ ] **Step 3: Commit**

```bash
git add package.json package-lock.json
git commit -m "chore: apply safe package updates"
```

---

### Task 2: Install Tailwind v4 and the Vite plugin

**Files:**
- Modify: `package.json` (tailwindcss version range bumps to ^4, @tailwindcss/vite added to devDependencies)

- [ ] **Step 1: Install Tailwind v4**

```bash
npm install tailwindcss@^4
```

Expected: `tailwindcss` in `package.json` dependencies updates to `^4.x.x`. No peer-dependency errors.

- [ ] **Step 2: Install the Vite plugin**

```bash
npm install -D @tailwindcss/vite
```

Expected: `@tailwindcss/vite` appears in `devDependencies` in `package.json`.

- [ ] **Step 3: Commit**

```bash
git add package.json package-lock.json
git commit -m "chore: install tailwindcss v4 and @tailwindcss/vite"
```

---

### Task 3: Wire the Vite plugin into Astro

**Files:**
- Modify: `astro.config.mjs`

- [ ] **Step 1: Update astro.config.mjs**

Replace the entire file content with:

```js
import { defineConfig } from 'astro/config'
import cloudflare from '@astrojs/cloudflare'
import react from '@astrojs/react'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  output: 'server',
  adapter: cloudflare({
    platformProxy: { enabled: true },
  }),
  integrations: [react()],
  vite: {
    plugins: [tailwindcss()],
  },
})
```

- [ ] **Step 2: Commit**

```bash
git add astro.config.mjs
git commit -m "feat: add @tailwindcss/vite plugin to Astro config"
```

---

### Task 4: Migrate the CSS entrypoint to Tailwind v4 syntax

**Files:**
- Modify: `src/styles/global.css`

- [ ] **Step 1: Replace global.css**

Replace the entire file content with:

```css
@import "tailwindcss";

@custom-variant dark (&:where(.dark, .dark *));

@theme {
  --color-surface: #0d1117;
  --color-panel: #161b22;
  --color-border: #21262d;
  --color-muted: #8b949e;
  --color-red-badge: #2d0f0f;
  --color-red-text: #f85149;
  --color-yellow-badge: #2d1f0f;
  --color-yellow-text: #e3b341;
  --color-green-badge: #0f2d12;
  --color-green-text: #3fb950;
  --color-purple-text: #a371f7;
  --font-mono: 'JetBrains Mono', ui-monospace, monospace;
}
```

What each part does:
- `@import "tailwindcss"` — replaces the three `@tailwind base/components/utilities` directives
- `@custom-variant dark` — replicates `darkMode: 'class'` from the old JS config; applies `dark:` utilities when `.dark` is present on any ancestor element
- `@theme {}` — replaces `theme.extend` from the old JS config; `--color-*` variables generate the same `bg-*`, `text-*`, `border-*` utilities as before; `--font-mono` generates `font-mono`

- [ ] **Step 2: Commit**

```bash
git add src/styles/global.css
git commit -m "feat: migrate global.css to Tailwind v4 CSS-first config"
```

---

### Task 5: Delete the obsolete config files

**Files:**
- Delete: `postcss.config.mjs`
- Delete: `tailwind.config.mjs`

- [ ] **Step 1: Delete the files**

```bash
rm postcss.config.mjs tailwind.config.mjs
```

- [ ] **Step 2: Commit**

```bash
git add -u postcss.config.mjs tailwind.config.mjs
git commit -m "chore: remove postcss and tailwind v3 config files"
```

---

### Task 6: Verify the full build and test suite

**Files:** None modified.

- [ ] **Step 1: Run the test suite**

```bash
npm test
```

Expected: all tests pass. The tests cover the analysis pipeline (TypeScript, not CSS), so they should be unaffected.

- [ ] **Step 2: Run the production build**

```bash
npm run build
```

Expected: build completes without errors. Astro compiles all pages, `@tailwindcss/vite` processes `global.css`, and the Cloudflare adapter bundles the output. If any CSS utility class is unrecognised, the build will warn — there should be no warnings.

- [ ] **Step 3: Smoke-test the dev server**

```bash
npm run dev
```

Open `http://localhost:4321`. Verify:
- Background colours render (dark surface/panel)
- Badge colours render (red/yellow/green)
- `font-mono` applies to code elements
- Dark mode toggle (if present) still works — the `.dark` class on `<html>` should activate `dark:` variants

- [ ] **Step 4: Stop the dev server and commit if clean**

If all looks good, no additional commit is needed — the migration is complete across the previous commits.
