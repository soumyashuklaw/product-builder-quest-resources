# Theory Side Quest

## The problem
Non-technical builders going through a structured build quest hit moments where they don't understand the underlying concept — how GitHub works, what an API actually is, what a database does, what a framework even means. Looking it up breaks flow and lands them in a tab full of jargon. They want a place inside the world they can pop into briefly to deepen understanding, then return to the main quest without losing their place.

## Who it's for
A learner partway through a multi-stage build quest — for example, a non-technical PM going through a product-building game — who hits a concept they want to understand more deeply, without leaving the world or pausing the main quest.

## What you'll build
An optional side bench in the quest world. The learner can visit any time after it unlocks. The bench holds a menu of theory cards — each card explains one concept with a short written explanation, a visual diagram, and 2–3 links to authoritative external resources (official docs, key videos, blog posts). Visiting a card does not affect main quest progress. The bench is decorative until unlocked; once unlocked the learner can return to it any time.

## In scope
- One side bench location, distinct from main quest stations
- Theory card data structure: title, one-paragraph explanation, visual diagram (static image or SVG), 2–3 external links
- 6–8 starter cards covering the most-asked concepts: GitHub, the terminal, what a repo is, what an API is, what a database is, what deployment means, what a framework is, what tests are for
- Side bench unlock at a sensible main quest milestone (likely after L1, once the learner has the tools installed)
- Bench UI: card menu; click a card to open its explanation panel
- Visited / not-visited state per card

## Out of scope
- Interactive quizzes or knowledge checks
- Any gating of main quest progress on theory cards
- User-generated cards, comments, or community contributions
- Adaptive surfacing (recommending cards based on main quest position)
- AI-generated explanations — cards are authored content
- Progress tracking beyond visited / not visited

## Stack
Next.js · Supabase · Vercel · GitHub
