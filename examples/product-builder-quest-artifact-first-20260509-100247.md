# Design: Product Builder Quest — Artifact-First

Generated: 2026-05-09
Mode: Startup

---

## Problem Statement

Non-technical PMs (5-10+ years experience) are getting laid off and failing to land new
roles because they have one specific, nameable gap: they've never actually built anything.
They can pass 8-10 rounds of rigorous interviews and lose the offer on the one round that
requires real technical judgment. The conventional solution — YouTube, Udemy, bootcamps —
teaches them to watch and understand. Nobody teaches them to ship.

The proposed product is a gamified, quest-based platform (web-first) where the main quest
is shipping a real product end-to-end using AI tooling as the engineering team. The output
of completing the main quest is an artifact — a live URL, a GitHub repo, and a 1-page
"what I built" brief — that a PM can open in a hiring manager's screen share and say:
"I built this."

---

## Demand Evidence

- 18,600 Instagram followers, growing ~100/day, organically around the PM problems content
- 400+ email subscribers (productmanagerproblems.com)
- Consistent DMs expressing strong interest in the platform
- Status quo pain confirmed: target users are watching YouTube videos to upskill after layoffs

No one has paid yet. Product doesn't exist. Pre-sales not attempted — founder plans
early-access discounted pricing to email list at launch. Demand is proven at the interest
layer; payment proof is the open question.

---

## Status Quo

Target users are watching YouTube tutorials after getting laid off. The specific consequence
they're living with: failing technical interview rounds (system design, architecture
questions) despite years of PM experience, and remaining unemployed as a result.

The workaround costs them: time, dignity, and job offers. YouTube doesn't produce an
artifact. It produces understanding without proof.

---

## Target User & Narrowest Wedge

**The person:** Daniel Digo. 10+ years as a PM. Got laid off. Found a perfect fit role.
Passed 8-10 rounds of rigorous interviews. Failed 1 — system design. No offer. Now
watching YouTube videos to upskill.

Daniel doesn't have a learning problem. He has a credential and performance problem. He
needs something he can point to in the next interview — proof he can do the thing, not
proof he watched someone else do it.

**The wedge:** One complete main quest (7 levels, web-first) producing a shipped product
Daniel can demo in an interview within 6-8 weeks. Every design decision — levels, side
quests, game mechanics — is evaluated against one question: does this get Daniel closer
to the demo?

**The artifact (end of main quest):**
- Live URL (deployed product)
- GitHub repo (with real commit history)
- 1-page "what I built" brief (positioning the technical decisions Daniel made)

---

## Premises

1. The target user is an experienced PM (5-10+ yrs) facing career extinction — not a
   junior PM trying to break in. The pain is acute and urgent, not aspirational.

2. The core value prop is "ship with AI," not "learn to code." The product teaches
   building using AI agents as the engineering team — a skill that's appreciating, not
   depreciating.

3. The main quest (end-to-end shipping) is the differentiator. Side quests provide
   contextual theory at the moment it's needed — not front-loaded.

4. Early access pricing to the 400-person email list at launch is the monetization wedge.
   Not pre-sales, not full price.

5. (Revised) Web-first. Desktop tooling (Cursor, terminals, dev tools) is introduced
   progressively when the build actually requires it — not as an upfront barrier.

---

## Cross-Model Perspective

SECOND OPINION (Claude subagent — reviewed structured summary only, no conversation context):

---

**1. Steelman**

This is a career survival product for a highly motivated, already-credentialed cohort who
have a single, precise skill gap standing between them and employment. The wedge is narrow
enough to execute (one main quest, one deliverable: a shipped product), the AI tooling
moment makes it possible right now when it wasn't two years ago, and the founder has an
organic audience that maps directly to the target user. If it works, it becomes the default
credential for "technical PM" in the post-AI job market.

**2. The Quote That Reveals Everything**

> "Daniel Digo — 10+ years as PM, got laid off, found a perfect fit role, passed 8-10
> interview rounds, failed 1 (system design), no offer."

This is not a learning problem. This is a credential and performance problem. Daniel doesn't
need a course — he needs proof he can do the thing, ideally something he can point to in
the next interview. The product should be designed around the artifact (the shipped thing),
not the curriculum. Every design decision should be evaluated against: does this get Daniel
something he can show a hiring manager in 6 weeks?

**3. The Wrong Premise**

Premise 5: Desktop-first is a deliberate product choice.

The target user is a recently laid-off PM — anxious, context-switching, consuming content
in fragmented sessions. Desktop-first raises the activation barrier at exactly the moment
when getting someone to complete Level 1 is the only thing that matters.

Evidence that would prove this right: if fewer than 40% of email list signups complete
Level 1 setup within 72 hours of getting access, desktop friction is the culprit. Track
drop-off at install, not at lesson completion.

**4. 48 Hours, One Engineer**

Next.js, Supabase, Vercel. Single locked linear flow.
- Landing page: "Apply for early access" + "what's your biggest technical gap right now?"
- Behind gate: Level 1 only. Seven steps, each is a prompt + one real action.
- At end of Level 1: auto-email "you're ready for Level 2 — it ships in [date]."
Skip: gamification UI, XP systems, side quests, study groups, desktop app, backend complexity.
Only metric: of people who get the link, what % complete Level 1?

---

*Premise 5 was revised as a direct result of this second opinion: desktop-first → web-first.*

---

## Approaches Considered

### Approach A: Cohort-as-Product
Run the 7-level journey live with 10-15 people from the email list. Manual facilitation
via Zoom/Discord. Charge real money.
- Effort: S | Risk: Low
- Validates the loop and earns revenue before building anything
- Can't test game mechanics; doesn't scale; you're the bottleneck

### Approach B: Web-First Quest Platform
Build Levels 1-3 as a web app with real gamification UI from day one. Agentic completion
checks, study group matching baked in, desktop tools at Level 2.
- Effort: L | Risk: Med
- Builds the actual vision; scales async; differentiates from Udemy on first session
- Months before launch; demand unproven; Level 1 completion rate unknown until built

### Approach C: Artifact-First (Chosen)
Design the experience backwards from the output: a shipped product the user can demo in
a hiring manager's screen share. Every quest evaluated against "does this get closer to
the demo?" End of main quest = live URL + GitHub repo + 1-page "what I built" brief.
The artifact is the credential.
- Effort: M | Risk: Low-Med
- Sharpest positioning ("get hired, not certified")
- Solves Daniel's actual problem, not a proxy
- Harder to explain in a headline; requires curation of what to build

---

## Recommended Approach

**Approach C — Artifact-First**, because the product's unique claim isn't "gamified
learning" (the LMS market has that) — it's "you will have built something real." Everything
else — the quests, the game mechanics, the side quests — is in service of producing that
artifact. Lead with the output, not the experience.

---

## Open Questions

1. What does the artifact actually look like? The shipped product needs to be specific
   enough to be achievable in 6-8 weeks AND impressive enough to matter in a senior PM
   interview. What do you build? (A simple AI agent? A basic SaaS? A portfolio page with
   a working backend?) This needs an answer before you can design the quest structure.

2. What does the game layer look like at minimum viable? XP, levels, streaks — which
   mechanics earn the "game" label without requiring months of UI work?

3. What's the pricing model? One-time purchase? Subscription? Cohort pricing?
   The email list needs a number before they'll pre-commit.

4. Who does the study group matching? Automated? Manual? What's the minimum viable
   version — a Slack channel or a proper matchmaking system?

5. How does the platform verify that someone actually shipped? Manual check? Automated
   URL test? This is the integrity moment — the credential only means something if it
   can't be gamed.

---

## Success Criteria

- 40%+ of early access users complete Level 1 within 72 hours of receiving access
- At least 3 users reach Level 7 (shipping) in the first cohort
- At least 1 user references their shipped product in a job interview (even anecdotally)
- 60%+ early access conversion rate from email list (people who open the email and sign up)
- First $10k in revenue before building Level 4+

---

## Distribution Plan

Owned: 18.6k Instagram + 400 email list. Both map directly to the target user.
No paid acquisition needed at launch — the audience exists.

Strategy:
1. Instagram: document the build process ("I'm building the thing I teach you to build")
2. Email list: early access offer, discounted pricing, personal note from founder
3. Word of mouth: one Daniel who ships and gets hired is worth 10,000 followers

---

## The Assignment

**Before you write a line of code or design a single quest level: decide what the
artifact is.**

Pick the exact thing a user ships at the end of the main quest. Make it specific enough
that you can describe it in one sentence and impressive enough that a hiring manager would
pause. Then work backwards — every level, every side quest, every game mechanic exists
to produce that one thing.

The artifact is the product. Everything else is delivery.

---

## What I noticed about how you think

- You said "Daniel" without being asked for a name. Most founders say "mid-level PMs"
  or "enterprise teams." The fact that you had a name and a story ready means you're
  already thinking in humans, not segments. That's rare and it's a real advantage.

- When asked about your MVP, you said "smallest to me is not very small." That's honest
  and it's a flag to watch. The best founders hold the grand vision AND can identify the
  minimum unit of value simultaneously. The assignment above is designed to force that
  discipline before you build.

- You revised desktop-first immediately when the logic was sound. No defensiveness. That
  speed of updating is a genuine strength — most founders defend their initial choices
  long past the point where the evidence has moved.

- You said "I don't want to sell air." That's an integrity instinct, and it will show in
  the product. Just make sure it doesn't become a reason to delay proof — the artifact-first
  design is your way to honor both.
