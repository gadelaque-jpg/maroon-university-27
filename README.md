# Maroon University 26–27

Student study grouping platform.

## Stack
React, TypeScript and Vite; Supabase for persistent data and authentication; Cloudflare Pages for hosting.

## Current preview
The frontend preview includes student registration, freely typed courses, a course-overlap grouping preview, and the requested timetable. Until Supabase is configured, registrations are stored only in the current browser. Do not invite students to use this as a live registration service.

## Local development
Install Node.js 20+, run npm install, copy .env.example to .env, fill in the public Supabase URL and anon key, then run npm run dev. Run npm run build to test production build.

## Supabase
Create a Supabase project and run supabase/schema.sql in its SQL Editor. Review authentication and row-level security before launch. Never expose the service-role key in browser code.

## Cloudflare Pages
Connect this repository. Build command: npm run build. Output directory: dist. Add VITE_SUPABASE_URL and VITE_SUPABASE_ANON_KEY as environment variables after setup.

## Not live yet
Secure admin login, database-backed registration and grouping, notification provider setup, email sending, Hubtel SMS integration and end-to-end testing remain to be implemented. No email or SMS is sent by this preview.