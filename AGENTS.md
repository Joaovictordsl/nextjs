# AGENTS.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project Overview

Next.js 16 application using the App Router, React 19, TypeScript 5, and Tailwind CSS 4.

## Commands

```bash
npm run dev      # Start development server at localhost:3000
npm run build    # Production build
npm run start    # Run production server
npm run lint     # Run ESLint
```

## Architecture

- **App Router**: All routes use the `app/` directory with file-based routing
- **Path alias**: Use `@/*` to import from the project root (e.g., `import { X } from "@/lib/utils"`)
- **Styling**: Tailwind CSS 4 with the new `@theme inline` syntax in `globals.css`
- **Fonts**: Geist Sans and Geist Mono loaded via `next/font/google` with CSS variables

## Key Conventions

- Server Components are the default; add `"use client"` directive only when needed
- Page components go in `app/[route]/page.tsx`
- Layouts go in `app/[route]/layout.tsx`
- ESLint uses flat config format (eslint.config.mjs)
