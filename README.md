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

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=laravel%2Cphp%2Cvue%2Cts%2Ctailwind%2Cmysql%2Cdocker%2Cnginx&theme=dark">
  <img src="https://skillicons.dev/icons?i=laravel%2Cphp%2Cvue%2Cts%2Ctailwind%2Cmysql%2Cdocker%2Cnginx&theme=light" alt="Laravel, PHP, Vue, TypeScript, Tailwind CSS, MySQL, Docker, Nginx">
</picture>

<sub>Also: Pinia, Sanctum, Playwright</sub>

> Source code is private. This repository is a project overview.
