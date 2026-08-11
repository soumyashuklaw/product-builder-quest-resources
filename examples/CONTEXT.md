# Product Builder Quest — Domain Context

## Core Concepts

### Quest
The end-to-end journey a user completes on the platform. One quest exists for the founding cohort: 7 levels producing a shipped product.

### Level
A single progression unit in the quest. 7 core levels (L1–L7) plus an optional Level 8 (Bonus). A level has one of three states: locked, active, or complete. Only one level is active at a time, but **completed levels stay enterable**: revisiting shows the full workbench — NPC dialogue, steps, all tutorial videos — with the submission form replaced by a completion card (completed status + submitted artifact). The level never loses content; it only swaps the form for the receipt.

### Bonus (Level 8)
An optional eighth level that appears after the quest completes. The quest is complete at L7 — Soumya Final is the completion ceremony — and L8 sits on the other side of it: it gates nothing, is never required, and not doing it never blocks "done". Structurally a level (workbench, artifact = Loom URL) in every other respect.

### Station
The physical Garage world representation of a level — the NPC's workbench. "Station Map" refers to the visual layout of all 7 stations. Station and Level refer to the same unit from two angles: Station is world/narrative language; Level is system/progression language.

### Artifact
What a user submits to complete a level — a verifiable real-world output (GitHub username, repo URL, preview URL, production URL, Loom URL at Bonus). Not a quiz answer. Not a self-report.

### Quest Complete
The moment a level's artifact passes verification. Triggers: level marked complete, next level unlocked, notification fired. The *quest itself* completes when L7's artifact passes — L8 (Bonus) is outside the completion boundary.

## User State Model

A user is described by **two axes plus one flag**. Session is not part of the model.

| | Values | Meaning |
|---|---|---|
| **paid** (axis) | false / true | Has this human paid? Source: `users.paid_at`. |
| **quest** (axis) | position in L1–L8 | Where they are: which levels complete, which active. |
| **onboarded** (flag) | false / true | Has the Onboarding scene been dismissed (via its Enter click)? A scene-visibility gate, not a state axis — it only decides whether `/quest` opens on Onboarding or Station Map. Onboarding stays replayable from the Station Map welcome card. |

**Session is plumbing, not state.** It answers "do we recognize which human this browser belongs to?" — a proof-of-identity mechanism under the model, never a peer concept to paid. Design surfaces reason about *known paid user* vs. *unknown visitor*; they never reason about "has a session".

_Avoid_: treating session, onboarded, or bonus as user-state axes.

### Access Rules

- **Known paid users never see pre-payment or auth surfaces.** `/`, `/game-intro`, `/pay`, `/pay/success`, `/auth` all redirect them to `/quest`. No per-page exceptions. Middleware is the single owner of this routing — pages assume the right audience and just render.
- **Sign-in is for paying customers only.** The `/auth` form checks `paid_at` before sending a magic link; unpaid emails get nothing. Static copy on the screen explains this and links to sign-up (`/game-intro`). The per-email response stays neutral so the form can't be used to probe which emails have paid.
- **Sign-in is discoverable.** Exterior and Game Intro carry a quiet "Sign in" link → `/auth`. Buy is the loud path; sign-in is the quiet one.
- **`/pay` is public.** Its job: if you haven't paid, it starts Stripe checkout — anonymous or signed-in-unpaid alike.
- **Magic-link failures don't distinguish, they recover.** One error state: "That link has expired or was already used — enter your email and we'll send a fresh one", with the form beneath and a static line "Requesting a new link cancels any older ones."
- **A paid user always has quest state — exactly one active level, unless all seven are complete.** If `/quest` finds no `quest_progress` rows (webhook crashed mid-seed) it re-seeds L1-active; if it finds rows but no active level (crash mid-advance, or any future drift) it activates the lowest incomplete level. Repairs happen on the spot and the page renders — never redirects.

### The Garage
The world in which the quest takes place. 1980s underground hacker garage aesthetic. Seven workbenches, one per level. Daniel works through the Garage front-to-back.

### NPC (Key Holder)
A fictional retro tech pioneer stationed at each workbench. Delivers the level briefing, narrates the Workbench Tutorials at that station, and hands the key when the artifact passes verification. One NPC per level: Dot (L1), Jean (L2), Carol (L3), Gordon (L4), Grace (L5), Ken (L6), Ada (L7). Voiced via ElevenLabs in two presets — a *dialogue* preset for dialogue card lines and a *tutorial* preset for sustained narration.

### Workbench Tutorial
Pure-screencast video at a station, narrated by that station's NPC in their ElevenLabs tutorial voice. 2–5 per level (V1–V5), optional, all visible upfront. Shows the action on screen; the NPC carries the demo through voice. Distinct from the Soumya V0 — the V0 frames the station, the Workbench Tutorial demonstrates the work.

### Soumya V0
Standalone ~1-min face-on-camera Soumya clip at the top of each station, above the Workbench Tutorial list. Frames the level, names the fear, sets time expectation, carries a real per-level dogfooding beat, hands off to the NPC by name. The only place Soumya appears inside the workbench — every other in-station moment belongs to the NPC.

### Daniel
The primary user persona. 10+ years of product, design, or strategy experience. Recently laid off or stuck. Failed a technical interview round despite passing many others. Needs an artifact — a live URL and GitHub repo — to show in the next interview. Does not have a learning problem. Has a credential and performance problem. Not PM-specific: UX designers, researchers, and strategists with the same gap are the same user.

### Founding Cohort
The first group of paying users. Pricing: $79 (date-limited), rising to $149 after deadline, $399 after first hire testimonial.

### Client Brief
A one-pager produced by running `/office-hours` (Startup mode) in Claude Code. Contains: problem statement, demand evidence, status quo, target user, approaches considered, open questions, success criteria. The client brief is the input to `/grill-with-docs`. Distinct from the PRD — the brief is the raw validated thinking; the PRD is the structured output. See `docs/design/product-builder-quest-artifact-first-20260509-100247.md` for an example.

### Lead
An email captured on the Shopify landing page that has *not* paid for the quest. Lives in Shopify only. The quest app has no knowledge of Leads.

### Paying Customer
An email that completed Stripe Checkout for the quest. Created in three places after payment, in this order: Stripe (canonical payment record), Supabase `public.users` (quest identity + access), Shopify Customer (marketing record). Email is the linking key across all three.

### Marketing Record
The customer-shaped row in Shopify. Holds segmentation tags (e.g. `founding_cohort`, `paid`, future quest-milestone tags) and is the data Soumya runs marketing campaigns against. Distinct from the Stripe payment record (financial) and the Supabase user (quest access).

### Shopify Sync (Scope A)
The one-way push from quest → Shopify for paying customers. Since #218 it runs **off the payment path entirely**: the Stripe webhook makes no Shopify calls; a daily cron (`/api/cron/shopify-sync`, scheduled 06:00 UTC in `vercel.json`) finds every user with `paid_at` set and `shopify_customer_id` null, upserts each into Shopify (GraphQL `customerByIdentifier` lookup → create if absent → `metafieldsSet`), and stores the returned Shopify customer ID on `public.users`. `scripts/sync-shopify-backlog.ts` runs the same reconciliation by hand when a customer must land in Shopify before the next tick. Marketing consent is implicit (paying = opted in), covered by a ToS surface in account settings. Scope B (level-milestone push) is explicitly out of scope until retention motion is proven.

**Push shape — native fields**: `email`, `accepts_marketing: true`. Name and any other enrichment data are NOT collected at checkout — Stripe Checkout stays minimal to maximize conversion. Name + role + other attributes are collected later via a separate post-payment enrichment campaign (backlog) that writes back to Shopify metafields.

**Push shape — customer metafields** (namespace: `product_builder_quest`):
- `is_paid: boolean`
- `is_founding_cohort: boolean`
- `quest_version: single_line_text` ("v1")
- `tier_amount: integer` (price paid, in cents)
- `paid_at: date_time`
- `stripe_session_id: single_line_text`

Metafields are used (not tags) so analytics aggregations remain typed (AVG tier, date-range cohorts, BI exports). Each metafield must have a definition created in Shopify admin (Settings → Custom data → Customers) before the integration ships, otherwise the values are stored as unstructured and miss segment builders and BI typing.

**Auth**: custom Shopify app installed in Soumya's store admin (Settings → Apps and sales channels → Develop apps). Tokens are minted on demand via the `client_credentials` grant (dev-dashboard tokens expire every 24h, so no static token in env — ADR 0002 amendment). Vercel env: `SHOPIFY_CLIENT_ID`, `SHOPIFY_CLIENT_SECRET`, `SHOPIFY_STORE_DOMAIN`. Scopes: `read_customers` (lookup), `write_customers` (create/update + metafields). The cron route additionally authenticates with `CRON_SECRET` (set in Vercel; Vercel's cron sends it automatically).

**Failure mode**: asynchronous, decoupled (#218 — supersedes the original "synchronous, fail-quiet" design). A total Shopify outage has zero effect on webhook latency or magic-link delivery, because the webhook never talks to Shopify. `paid_at` set + `shopify_customer_id` null is the durable "pending sync" marker — no queue table. Delivery cadence: worst case ~24h after payment (next 06:00 UTC cron tick), acceptable because the record is only used for marketing segmentation. Failed or skipped syncs make the cron return 500, so the run shows up failed in Vercel's cron dashboard (loud failure, per ADR 0002); the fix is re-running the cron or the manual script once Shopify recovers.

**Email-mismatch policy (lead → paying)**: accept the dupe. If a customer signed up as a lead on the landing page with one email (e.g. personal) and pays via Stripe with another (e.g. work expense card), Shopify gets two customer records. We do not attempt to detect or auto-merge across the lead/payment boundary because there's no shared identifier and fuzzy matching is unreliable. When dupes accumulate, Soumya runs Shopify's admin duplicate-detection view (~quarterly) and merges via `customerMerge` API. Cost: occasional double-email; marketing campaigns may reach two addresses for one human.

**Refund and chargeback policy**: deferred. Stripe `charge.refunded` and `charge.dispute.created` are NOT yet handled. Soumya needs to define the refund product experience first. Until then, refunds happen manually in Stripe and Shopify is not updated — segment "paying customers" will include people who got refunds. Tracked in backlog.

### Resources Repo
Public GitHub repo at `github.com/soumyashuklaw/product-builder-quest-resources`. Contains two folders: `skills/` (Claude Code skills installed progressively per level) and `ideas/` (5 scoped product briefs Daniel can pick from at L2). Skills are credited to their original authors (Matt Pocock, Garry Tan) inline.

### Ideas Repo
The `ideas/` folder in the Resources Repo. Five scoped product briefs — each a real tool the quest community needs built. Daniel either picks one at L2 or brings their own idea. Picking from the ideas repo is designed to feel like contributing to open source — the product Daniel builds may eventually become a side quest on the platform.

### Skill (Progressive Install)
Claude Code skills are installed at the level where they are first used — not all upfront in L1. Each level's workbench steps include exact resource links to the relevant skills. Daniel pastes the link into Claude Code and asks it to install the skill.

| Level | Skills installed |
|-------|-----------------|
| L2 | `office-hours`, `grill-with-docs`, `to-prd` |
| L3 | `prototype` |
| L4 | `to-issues`, `zoom-out` |
| L5 | none — greenfield design is plain-Claude territory, no skill |
| L6 | `triage`, `tdd`, `diagnose` |
| Bonus | `office-hours` (already installed at L2) |

## Copy Guidelines

**Inclusive language**: All copy — completion beats, UI text, NPC lines — must work for UX designers, researchers, strategists, and founders, not just PMs. Avoid role-specific language ("PMs have always...", "non-technical PMs"). Name the behaviour or fear instead of the role.

**Completion beat formula**: Credential first, then one factual line that names the gap just closed — without prescribing the emotion. Avoid adjectives about difficulty, celebration language, telling Daniel how to feel.

| Level | Completion beat |
|-------|----------------|
| L1 | "Most people never open a terminal. Yours is set up." |
| L2 | "Most PRDs live in Confluence. Yours lives in your repo. One of those your tools can actually use." |
| L3 | "Most prototypes live in Figma. Yours lives in your repo — and it's about to shape what you build." |
| L4 | "The terminal didn't break. You have a running scaffold and a build plan informed by your prototype. That's further than most ever get." |
| L5 | "You wrote the system before you wrote the code. That's the order most builds never get right." |
| L6 | "Every test green. And it's running on a URL you can send a stranger. That's twice you proved it works." |
| L7 | "A live URL. You opened it in a fresh browser, tried to break it, and it held. That's what 'live' means." |

## Scene Flow

The full user journey has two phases: pre-payment and in-quest.

**First visit (pre-payment):**
Exterior → Game Intro → Stripe Checkout → [close tab, check email] → magic link → Onboarding → Station Map

**Return visits (onboarding already seen):**
Lands directly on Station Map.

| Scene | When shown | Job |
|---|---|---|
| Exterior | Cold entry, pre-payment | Sets the Garage world. Soumya at the door. "Enter" CTA. |
| Game Intro | After Exterior, pre-payment | Sells the concept. Text + video combo. "Pay Once to Enter" CTA → Stripe. |
| Onboarding | Post-payment, magic link arrival | Orients Daniel. Full lay of the land — 7 stations, what he'll build, what he'll walk away with. "Enter" CTA → Station Map. |
| Station Map | After Onboarding, and on all return visits | Full Garage visible. All 7 benches. Completed benches glow. Active bench pulses. |
| Level Intro | After clicking an active bench | Close-up of the NPC's workbench. Transition beat before the Workbench screen. |
| Workbench | Active level experience | CRT screen aesthetic. NPC dialogue. Steps. Tutorial videos. Submission form. |
| Level Complete | After artifact submission | NPC unlocking line. Artifact displayed. Continue → Station Map (or Soumya Final if L7). |
| Soumya Final | After L7 complete | The quest-completion ceremony. Soumya closes the loop. All 7 benches glow. Bonus (Level 8) appears. |
| Bonus | After Soumya Final | Optional Level 8. Final Loom demo, cohort playlist, office hours. |

**Navigation chrome**: every authenticated screen carries a minimal persistent header — "GARAGE MAP" (left, → Station Map; inert on the map itself) and "ACCOUNT" (right, → `/account`). No progress indicator, no logout in the header (logout lives in Account). Onboarding replay is reached via the Station Map welcome card, not the header. Completed benches on the Station Map are clickable and re-enter the level in revisit mode.

## Data Model

```
users: id, email, paid_at (nullable), created_at
quest_progress: id, user_id, level_id (1–7), status (locked|active|complete), artifact (nullable text), completed_at (nullable)
```

**Ops invariant**: never delete a `public.users` row without deleting the matching `auth.users` row — an orphaned session reads as unpaid and a paying customer gets asked to pay again (via middleware's users read, or via `/quest`'s own users read when the cached `app_metadata.paid_at` claim lets the session through middleware). No code heals this; it's a restore-the-row support case.

### Preview Route

`/preview` — a dev-only storyboarding surface at `http://localhost:3000/preview`. Renders every scene in isolation with a toolbar for scene switching and a level picker for NPC-specific screens. No auth required. Used by Soumya for storyboarding and design review.

## When Starting Development Work

Before writing any code, read:

1. `docs/prd.md` — full spec: modules, data model, API routes, testing decisions, and the narrative
2. Open GitHub issues for the task — acceptance criteria and blockers: `gh issue view <number> --repo soumyashuklaw/product-builder-quest`
3. `supabase/schema.sql` — authoritative data model
4. `content/levels.ts` — content layer shape (NPC config, artifact fields per level)
5. `src/lib/quest-engine.ts` + `src/lib/quest-engine.test.ts` — the pattern for tested modules

For TDD specifically, the PRD section "Testing Decisions" defines what to test (Quest Engine only) and the expected behaviors.

## Stack
- Framework: Next.js
- Database: Supabase
- Deployment: Vercel
- Payments: Stripe Hosted Checkout (server-side `checkout.sessions.create`) + webhook
- Email: Resend
- Video hosting: Vimeo Pro — domain-locked embeds, URLs stored in Content Layer config
