# Vocab Quiz

## The problem
PMs studying for technical interviews struggle to retain system design and engineering vocabulary because they read definitions once and move on, with no active recall practice.

## Who it's for
A non-technical PM who is two to four weeks out from a technical interview and wants a quick daily drill to cement 50–100 terms they keep forgetting.

## What you'll build
A flashcard-style quiz app with a deck of system design and technical vocabulary terms (e.g. "idempotency", "eventual consistency", "sharding", "p99 latency"). Each session shows a term, the user types or selects a definition, and the app marks it correct or incorrect with a brief plain-English explanation. Results are tracked per term in Supabase so the app surfaces the terms the user misses most.

## In scope
- Pre-loaded deck of 60 terms across four categories: databases, APIs, scalability, and product-technical tradeoffs
- Flashcard UI: show term → user inputs or selects definition → reveal answer with explanation
- Two modes: free-text answer (AI-graded) and multiple choice (4 options)
- Per-term tracking: correct count, incorrect count, last seen date — stored in Supabase
- "Focus on my weak spots" mode that surfaces the bottom 20% most-correct terms first
- Simple email + magic link auth via Supabase Auth

## Out of scope
- User-added custom cards
- Spaced repetition algorithm (SRS) — use simple frequency weighting instead
- Leaderboards or social features
- Mobile app or offline mode
- Audio pronunciation

## Stack
Next.js · Supabase · Vercel · GitHub
