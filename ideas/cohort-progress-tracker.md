# Cohort Progress Tracker

## The problem
Product Builder Quest founding cohort members are building in parallel but have no shared visibility into what everyone has shipped, making it hard to stay motivated and learn from each other.

## Who it's for
A founding cohort member who wants to see at a glance what their peers have built and shipped, and share their own progress without it feeling like a chore.

## What you'll build
A public-facing web page that shows a card for each cohort member with their name, the project they are building, the current level they have reached, and a link to their deployed app or repo. Members submit or update their card via a simple password-protected form (one shared cohort password). The page is publicly viewable with no login required, designed to be shareable on social media.

## In scope
- Public progress board: grid of member cards, each showing name, project title, current level (L1–L6), short one-line description, and optional live link
- Password-protected submission form (single shared cohort password stored as an env var)
- Data stored in Supabase (one row per member, upserted on resubmission)
- Admin can toggle a member card's visibility without deleting
- Responsive grid layout, mobile-friendly
- Each card links out to the member's deployed project or GitHub repo if provided

## Out of scope
- Individual member logins or profiles
- Comments or reactions on cards
- Automated GitHub/Vercel integration to pull progress data
- Email notifications
- Analytics or view counts

## Stack
Next.js · Supabase · Vercel · GitHub
