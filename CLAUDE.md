# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Next.js 15.4.5 application created with `create-next-app`, using TypeScript, Tailwind CSS 4, and the App Router architecture.

## Development Commands

- `npm run dev` - Start development server with Turbopack (opens on http://localhost:3000)
- `npm run build` - Build production version
- `npm run start` - Start production server
- `npm run lint` - Run ESLint checks

Alternative package managers are supported: `yarn`, `pnpm`, or `bun` can be used instead of `npm`.

### Testing

This project uses Next.js's built-in Jest support. To run tests:
- Tests should be placed in `__tests__` directories or use `.test.ts/.test.tsx` naming
- Run tests with Jest (no test runner currently configured in package.json)
- Use `npm test` if test scripts are added later

## Architecture

### Tech Stack
- **Framework**: Next.js 15 App Router with TypeScript (strict mode enabled)
- **Styling**: Tailwind CSS 4 with PostCSS processing
- **Build Tool**: Turbopack for fast development builds
- **Fonts**: Geist Sans and Geist Mono loaded via `next/font/google`

### TypeScript Configuration
- Strict mode enabled with full type checking
- Path mapping: `@/*` resolves to `./src/*`
- ES2017 target with ESNext modules
- Incremental compilation enabled

### Build Pipeline
- **PostCSS**: Configured with `@tailwindcss/postcss` plugin
- **ESLint**: Extends Next.js core web vitals and TypeScript rules
- **Turbopack**: Used in development for fast rebuilds

### Key Files

- `src/app/layout.tsx` - Root layout with font configuration and global styling
- `src/app/page.tsx` - Main page component
- `src/app/globals.css` - Global styles with dark mode support via CSS custom properties
- `next.config.ts` - Next.js configuration (minimal default setup)
- `eslint.config.mjs` - ESLint configuration extending Next.js rules
- `postcss.config.mjs` - PostCSS configuration for Tailwind processing
- `tsconfig.json` - TypeScript configuration with strict settings

### Styling Patterns

The project uses Tailwind CSS 4 with CSS custom properties for theming:
- Light/dark mode handled via `prefers-color-scheme` media query
- Custom properties defined in `globals.css` for `--background` and `--foreground`
- Font variables (`--font-geist-sans`, `--font-geist-mono`) applied via CSS classes
- Tailwind processed through PostCSS plugin

When editing styles, maintain the existing pattern of using Tailwind utilities with the established CSS custom property system for theme values.