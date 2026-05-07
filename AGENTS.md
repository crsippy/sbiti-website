# AGENTS.md — SB College of Engineering & Pvt ITI Website

This document describes the architecture, conventions, and non-obvious decisions for AI agents working on this codebase. This is a complete rebuild of the scaffold marketing template into a college website.

## Project Overview

Single-page marketing/information website for SB College of Engineering & Private ITI in Cherthala, Alappuzha District, Kerala. Built on TanStack Start (React 19 + TanStack Router) deployed on Netlify.

### Tech Stack

| Layer | Technology |
|-------|------------|
| Framework | TanStack Start |
| Frontend | React 19, TanStack Router v1 |
| Build | Vite 7 |
| Styling | Tailwind CSS 4 + inline styles |
| Forms | Netlify Forms |
| Fonts | Playfair Display (Google Fonts) |
| Language | TypeScript 5.7 (strict mode) |
| Deployment | Netlify |

## Directory Structure

```
src/
  routes/
    __root.tsx        # Root shell: <html>, <head>, HeadContent, Scripts, Google Fonts link tags
    index.tsx         # ENTIRE website — all sections, components, and data in one file
  styles.css          # Tailwind import + global resets only
public/
  contact-form.html   # Netlify Forms static skeleton (critical — do not remove or rename)
  favicon.ico
  placeholder.png
```

## Key Architecture Decisions

### Single-File Design
All components, data, and logic live in `src/routes/index.tsx`. For a marketing site with this scope, this is intentional — splitting into component files adds navigation overhead without meaningful benefit. The scaffold's `src/data/` and `src/components/` directories are unused and can be deleted.

### Inline Styles vs Tailwind
The site uses inline `style` props for the majority of styling. This was chosen because:
- Complex stateful styles (hover colors, animation delays, conditional transforms) co-locate with their components
- Avoids Tailwind class-name explosion for design-heavy hero/card UIs
- Makes `onMouseEnter`/`onMouseLeave` state transitions straightforward

Tailwind is still imported for its reset/base layer and for basic utility classes in a few places.

### Netlify Forms
The contact form uses Netlify Forms via AJAX. Two files are critical:
1. `public/contact-form.html` — static HTML skeleton that Netlify scans at build time to register the form named `sb-contact`. All field names must match the React form.
2. The React `<form>` in `index.tsx` POSTs to `/contact-form.html` with `Content-Type: application/x-www-form-urlencoded`.

**Do not rename** `name="sb-contact"` without updating both files simultaneously.

### Fonts
Google Fonts `Playfair Display` (600/700/800) is loaded via `<link>` tags in `__root.tsx` head config. This is the display/heading font. Body text uses Georgia serif stack (no additional font loaded to save bandwidth).

### Animations
- All animations use CSS `transform` and `opacity` only
- Scroll-triggered reveals use `IntersectionObserver` via the `useIntersection` hook defined inline
- Card stagger uses `transitionDelay` with index-based multipliers (e.g., `index * 0.08 + 's'`)
- WhatsApp pulse uses a CSS `@keyframes` animation defined in the inline `<style>` block

### WhatsApp Button
Floating button links to `wa.me/919447000000` — **this is a placeholder number**. Replace with actual college WhatsApp number before launch.

### Gallery
Gallery items use styled `div` placeholders with SVG grid pattern overlays. Replace with actual `<img>` tags for real campus photos when available.

## Content to Update Before Launch

1. WhatsApp phone number in `WhatsAppButton` component
2. Phone numbers in the Contact section info list
3. Email address in the Contact section
4. Gallery items — replace SVG placeholders with actual photos
5. Faculty details if different from current data
6. Admission year string ("2024–25") in Hero section and course card headers
7. Intake seat counts per course if different

## Development Commands

```bash
npm run dev      # Start dev server on port 3000
npm run build    # Production build to dist/client
```

## Conventions

### Naming
- Components: PascalCase, defined inside `index.tsx`
- Hooks: camelCase (`useIntersection`)
- Data arrays: camelCase (`courses`, `faculty`, `galleryItems`)

### TypeScript
- Strict mode enabled
- Import paths use `@/` alias (configured in `tsconfig.json`)
- Inline component props typed with `{ member: typeof faculty[0], index: number }` pattern

### State Management
- React hooks (`useState`, `useEffect`, `useRef`) only — no external libraries
- Form state: local `useState` per form field object
- Scroll state: `useIntersection` hook using `IntersectionObserver`
