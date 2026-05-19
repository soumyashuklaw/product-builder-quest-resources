# JD Analyzer

## The problem
PMs applying for new roles can't quickly tell which requirements they meet, which they're missing, and what to emphasize — so they either oversell or undersell themselves.

## Who it's for
A PM actively job hunting who pastes in a job description and wants an honest gap analysis against their current skills before they apply or prep for an interview.

## What you'll build
A two-panel web app: users paste a job description on the left and a plain-text summary of their experience on the right, then click Analyze. The app returns a gap analysis with three sections — strong matches, partial matches (needs more evidence), and gaps — with a short explanation for each item and a suggested talking point to address weaknesses.

## In scope
- Two text inputs: job description and self-summary (each up to ~2,000 words)
- AI-generated gap analysis organized into: Strong Match, Partial Match, Gap
- Each item gets a one-sentence rationale and, for gaps/partials, a suggested talking point
- Results displayed in a clean list format, copyable as markdown
- No login required — all ephemeral, nothing stored

## Out of scope
- Resume parsing (PDF/DOCX upload)
- Rewriting or editing the user's resume
- Job board integrations or scraping
- Saved analyses or history
- Salary benchmarking

## Stack
Next.js · Supabase · Vercel · GitHub
