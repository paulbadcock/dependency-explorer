# Tailwind v4 Migration + Package Updates

**Date:** 2026-06-04
**Status:** Approved

## Goal

Migrate from Tailwind CSS v3 (PostCSS-based) to Tailwind CSS v4 (Vite plugin), and apply all safe package updates. Zero source file changes required.

## Package Updates

### Safe updates (npm update)
| Package | From | To |
|---|---|---|
| `astro` | 6.3.8 | 6.4.4 |
| `@astrojs/cloudflare` | 13.5.5 | 13.6.1 |
| `@astrojs/react` | 5.0.5 | 5.0.7 |
| `@cloudflare/workers-types` | 4.20260527.1 | 4.20260604.1 |
| `vitest` | 4.1.7 | 4.1.8 |
| `wrangler` | 4.95.0 | 4.98.0 |

### Tailwind upgrade
- Install `tailwindcss@^4` and `@tailwindcss/vite`
- `tailwindcss` package bumps in-place (no uninstall needed)
- PostCSS remains installed but is no longer used by Tailwind

## Config Changes

### `astro.config.mjs`
Add `vite.plugins` importing `@tailwindcss/vite`. No other changes.

```js
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  // ... existing config ...
  vite: {
    plugins: [tailwindcss()],
  },
})
```

### Delete `postcss.config.mjs`
Replaced entirely by the Vite plugin.

### Delete `tailwind.config.mjs`
Replaced by the `@theme {}` block in `global.css`.

### `src/styles/global.css`
Full replacement content:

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

## Source Files

No changes. All utility classes (`bg-surface`, `text-red-text`, `bg-green-badge`, `font-mono`, etc.) are generated identically from `--color-*` and `--font-*` variables in v4.

## Verification

1. `npm run build` — must complete without errors
2. `npm test` — all tests pass
3. Manual check: open dev server and confirm colours, dark mode toggle, and badge styles render correctly
