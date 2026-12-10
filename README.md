# SIMAJID

Mosque management platform. Each mosque registers, gets its own panel, and keeps its finances, zakat, qurban, and waqf records in one place. A separate admin console runs the platform.

![SIMAJID](assets/preview.png)

**Role** Solo developer (backend, web, admin) · **Status** Live, in active development · **Site** [simajid.org](https://simajid.org)

## Features

- Cash in and out, infaq, and donations
- Zakat fitrah and zakat mal, with proportional distribution and printed receipts
- Qurban participants, animals, and meat distribution, with yearly resets
- Waqf assets and funds
- Announcements, articles with tags, and a contributor submission queue
- Public landing page with a CMS, crawler-friendly HTML, and a dynamic sitemap
- Admin console: mosque registration review, activity logs, maintenance mode, and database backups

## How it's built

Three apps, designed and built solo:

- **Backend**: Laravel REST API with Sanctum token auth and server-side HTML sanitization
- **Mosque panel**: Vue 3, TypeScript, Pinia, Tiptap editor, and GSAP on the landing page
- **Admin panel**: Vue 3 and TypeScript

Docker and Nginx for deployment, Playwright for end-to-end tests, and Cloudflare Turnstile on public forms.

## Stack

Laravel · Vue 3 · TypeScript · Pinia · Tailwind CSS · MySQL · Docker · Nginx · Playwright

> Source code is private. This repository is a project overview.
