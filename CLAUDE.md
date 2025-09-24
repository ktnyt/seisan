# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a SvelteKit project named "seisan" using:
- **SvelteKit** with Svelte 5 runes syntax (`$props`, `@render`)
- **Tailwind CSS v4** integrated via Vite plugin
- **TypeScript** with strict mode enabled
- **Vitest** for unit testing (split between browser and server environments)
- **Playwright** for e2e testing

## Essential Commands

```bash
# Development
npm run dev           # Start dev server
npm run dev -- --open # Start and open in browser

# Build & Preview
npm run build         # Build for production
npm run preview       # Preview production build

# Quality Checks
npm run check         # Type-check with svelte-check
npm run lint          # Run Prettier check and ESLint
npm run format        # Auto-format with Prettier

# Testing
npm run test:unit     # Run unit tests with Vitest
npm run test:e2e      # Run e2e tests with Playwright
npm run test          # Run all tests (unit + e2e)
```

## Project Structure

- **Routes**: Located in `src/routes/` following SvelteKit file-based routing
- **Components & Libraries**: Use `$lib` alias (maps to `src/lib/`)
- **Styles**: Tailwind CSS imported in `src/app.css`
- **Tests**:
  - Browser tests: `src/**/*.svelte.{test,spec}.{js,ts}`
  - Server tests: `src/**/*.{test,spec}.{js,ts}` (excluding `.svelte.` pattern)
  - E2E tests: `e2e/` directory

## Development Notes

- Uses Svelte 5 runes syntax (`$props()`, `@render`, etc.)
- TypeScript strict mode is enabled
- Tailwind CSS v4 is configured through Vite plugin
- Browser tests run on Chromium via Playwright provider