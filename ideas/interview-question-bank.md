# Interview Question Bank

## The problem
Non-technical PMs preparing for senior product roles have no structured way to practice system design and technical interview questions with honest, calibrated feedback.

## Who it's for
A PM with 3–5 years of experience who has a system design round coming up and is practicing solo, unsure if their answers are actually good.

## What you'll build
A web app where users pick a question category (API design, database schema, scaling, etc.), receive a randomized question, type or paste their answer, and get structured AI feedback scored across clarity, completeness, and technical depth. Each session is saved so users can track improvement over time.

## In scope
- Question bank with at least 20 questions across 4 categories (API design, data modeling, scaling, product-technical tradeoffs)
- Free-text answer submission per question
- AI-generated feedback with a score on three dimensions: clarity, completeness, technical depth
- Session history saved to Supabase so users can review past attempts
- Simple auth (Supabase Auth, email + magic link)
- Responsive single-page layout, no fancy animations

## Out of scope
- Voice input or recording
- Multiplayer or peer review modes
- Custom question submission by users
- Spaced repetition scheduling
- Mobile app

## Stack
Next.js · Supabase · Vercel · GitHub
