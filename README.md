# Canalside Luxury Apartments

Showcase website for **Canalside Luxury Apartments** in Manchester, built with Next.js 14, TypeScript, Tailwind CSS, and Framer Motion.

## What It Is

A multi-page real estate marketing site presenting luxury apartment listings, location details, brand story, and contact information with a dark editorial aesthetic and `Playfair Display` typography.

## Current Status

Complete prototype / Dormant. Created and last updated on **2024-09-29** (`40c79a5 Optimize image loading for better performance`).

## Key Features

- **Pages:** `/` (home), `/apartments`, `/location`, `/about`, and `/contact`, plus a custom `loading.tsx` boundary.
- **Animations & Media:** Full-screen slider (`full-screen-slider.tsx`), scrolling text banner (`scrolling-text.tsx`), Framer Motion `animation-wrapper.tsx` and `page-transition.tsx`.
- **Optimized Imagery:** Compressed `.webp` versions alongside source `.jpg` images in `public/images/`.

## Tech Stack

- **Framework:** Next.js 14.2.13 (App Router), React 18, TypeScript
- **Styling:** Tailwind CSS 3.4, `Playfair Display` via `next/font/google`
- **Animation & Icons:** Framer Motion 11, `react-icons`
- **Tooling:** ESLint 8 (`eslint-config-next`)

## Project Structure

```text
├── public/images/             # Apartment, skyline, exterior/interior & map assets (.jpg & .webp)
└── src/
    ├── app/
    │   ├── about/
    │   ├── apartments/
    │   ├── contact/
    │   ├── location/
    │   ├── globals.css
    │   ├── layout.tsx
    │   ├── loading.tsx
    │   └── page.tsx
    └── components/
        ├── animation-wrapper.tsx
        ├── footer.tsx
        ├── full-screen-slider.tsx
        ├── header.tsx
        ├── page-transition.tsx
        └── scrolling-text.tsx
```

## Getting Started

Both `package-lock.json` and `bun.lockb` are present.

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to view the site.

### Available Scripts

- `npm run dev` — Start the development server
- `npm run build` — Build for production
- `npm run start` — Start the production server
- `npm run lint` — Run ESLint

## Known Gaps / Next Steps

- Both `.jpg` and `.webp` copies of images are kept in `public/images/`.
- Both `package-lock.json` and `bun.lockb` are committed.
- No backend form submission handler or automated tests are included.
