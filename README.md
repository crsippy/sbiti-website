# SB College of Engineering & Private ITI — Cherthala

Official website for SB College of Engineering & Private ITI, a NCVT-affiliated technical training institution in Cherthala, Alappuzha District, Kerala.

## Overview

A modern, single-page marketing and information website built with TanStack Start (React 19 + TanStack Router). The site showcases the college's trade courses, faculty, gallery, and provides an admission enquiry form.

## Key Features

- **Hero section** with admission highlights and Apply Now CTA
- **Courses section** — five NCVT trades: Diesel Mechanic, Fitter, Draughtsman Civil, Electronics Mechanic, RACT
- **Faculty section** — instructor profiles with experience highlights
- **Photo Gallery** — campus life and workshop imagery grid
- **Contact / Enquiry Form** — Netlify Forms powered with client-side validation
- **Floating WhatsApp button** for instant student enquiries
- **Responsive design** — fully mobile-friendly with hamburger menu
- **Smooth scroll animations** via IntersectionObserver

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | TanStack Start (React 19) |
| Routing | TanStack Router v1 (file-based) |
| Build | Vite 7 |
| Styling | Tailwind CSS 4 + inline styles |
| Forms | Netlify Forms |
| Fonts | Playfair Display (Google Fonts) |
| Deployment | Netlify |

## Color Palette

- Navy Blue: `#0A1C48` (primary dark)
- Deep Navy: `#060F2B` (background/footer)
- Gold Accent: `#C9A227` (CTAs, highlights)
- Light Blue-Gray: `#F5F7FA` (section backgrounds)
- White: `#FFFFFF` (cards, form background)

## Local Development

```bash
npm install
npm run dev        # Start dev server on port 3000
```

Or use the Netlify CLI for full platform feature emulation (recommended for testing forms):

```bash
netlify dev        # Starts on port 8888 with Netlify features
```

## Build

```bash
npm run build      # Production build to dist/client
```

## Netlify Forms

The contact form uses Netlify Forms. A static HTML skeleton at `public/contact-form.html` registers the form at build time (required for TanStack Start/React apps). Form submissions are handled via AJAX fetch with `application/x-www-form-urlencoded` encoding.

## Project Structure

```
src/
  routes/
    __root.tsx       # Root layout, head meta, Google Fonts
    index.tsx        # Entire single-page website
public/
  contact-form.html  # Netlify Forms static skeleton
```
