# The Classroom

A student blogging space powered by Cloudflare Workers and D1.

## Features
- Participant sign-up and login (passwords are PBKDF2-hashed).
- Separate administrator login and administrator roles.
- Posts, categories, search, comments, likes, and image attachments.
- Reporting, moderation, participant suspension, and restoration.
- Secure HTTP-only session cookies.

## Privacy and safety
- The site is open to anyone who has its URL; a public GitHub repository is separate from website access.
- Display names use the First L. format, but are not identity verification.
- Do not post personal information. Image uploads are limited to 250 KB and support PNG, JPG, and WebP.
- Admin passwords are stored as Cloudflare Worker secrets, never in this repository.
- Review reports and moderate posts regularly.

## Deployment
The Worker is deployed as `the-classroom` with a D1 binding named `DB`. Its D1 database is `the-classroom-db`. Configure the `ADMIN_PASSWORD` Worker secret in Cloudflare before using administrator login.

The main application is in `worker.js`.
