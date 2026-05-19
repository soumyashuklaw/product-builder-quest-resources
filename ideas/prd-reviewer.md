# PRD Reviewer

## The problem
PMs write PRDs in isolation and only get feedback after sharing with their team — by which time misalignments are expensive to fix.

## Who it's for
A PM at a mid-size company who wants fast, structured critique on a draft PRD before bringing it to engineering or leadership.

## What you'll build
A single-page app where users paste in a PRD (plain text or markdown), then receive a structured critique from a simulated panel of three reviewers — an engineer, a designer, and a PM lead — each surfacing different types of gaps. The critique is presented as a card-per-reviewer layout with specific, actionable callouts.

## In scope
- Text area for pasting a PRD (up to ~5,000 words)
- Three AI reviewer personas: Engineer (feasibility, unknowns), Designer (user clarity, edge cases), PM Lead (strategy, success metrics)
- Each reviewer produces 3–5 specific, labeled callouts (e.g. "Missing: definition of done for the core flow")
- Output displayed as three side-by-side cards
- Option to copy the full critique as markdown
- No login required — session is ephemeral

## Out of scope
- Saving or storing PRDs
- Inline document editing
- Commenting threads or collaboration
- Custom reviewer personas
- PDF or DOCX upload

## Stack
Next.js · Supabase · Vercel · GitHub
