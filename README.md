# SOSAMB — Ambulance Services Website

A French-language website for SOS Ambulance, presenting ambulance and medical transport services in the Rabat–Salé area. The focus is making service information and contact options easy to find.

## Features

- Dedicated pages for patient assistance, emergency interventions and medical transport.
- Contact information, frequently asked questions and service enquiries.
- Photo gallery, testimonial sections and French-language resource articles.
- Page metadata and social sharing previews.
- Reusable interface components and animated presentation.

## Technology

Next.js App Router, React, JavaScript, Tailwind CSS, Sass, AOS, React Spring and React Icons.

## Structure

- `src/app/` — public pages and routing.
- `src/components/` — reusable website components.
- `src/constants/contact.js` — shared contact configuration.
- `public/` — static assets.

## Local development

With Node.js and npm installed:

```bash
npm ci
npm run dev
```

Open http://localhost:3000. For production, run `npm run build` followed by `npm start`. Use `npm run lint` for code checks.

This repository documents the website interface and content, not a live ambulance dispatch or clinical management system.
