# PRD: Product Builder Quest — Platform v1

## Problem Statement

Experienced PMs, designers, researchers, and strategists keep trying to learn to build by watching. They take the courses, pass the certs, read the books — and end up knowing more than ever without being able to ship anything. The reason isn't a learning gap. It's that you don't become a builder by watching someone build. You become a builder by building. The conventional response — courses, bootcamps, tutorials — never closes that gap because it's the wrong shape of activity. And the abstract-it-all-away tools (Lovable, Replit, v0) produce things that look like products but teach no transferable skills.

## Solution

A gamified, quest-based web platform where the main quest is shipping a real product end-to-end using AI tooling (Claude Code, Vercel, Supabase, GitHub). The platform is structured as a locked linear progression of 7 levels plus a bonus Complete step. Each level has one unambiguous "Quest Complete" moment tied to a real, verifiable action — not a quiz, not a self-report.

The output of completing the main quest is an Artifact: a GitHub repository containing every document produced along the way (PRD, UI prototype, technical design, working code) and a live Vercel URL the user can open in a hiring manager's screen share and say: "I built this."

Users bring their own tooling (Claude Code, GitHub, Vercel, Supabase). The platform tracks progress, verifies completion, and unlocks the next level.

## Narrative & Game Design

### The Fantasy

The core fantasy is identity shift — not "I completed a course" but "I am someone who ships." Every mechanic, every NPC line, every completion beat exists to make that identity feel increasingly true as Daniel progresses. The artifact (live URL + GitHub repo) is the proof of arrival.

### The World: The Garage

Aesthetic: 1980s underground hacker garage. Dark concrete walls, exposed conduit, neon cyan and magenta tube lights, green phosphor CRT screens as primary light source. Think Homebrew Computer Club meets early cyberpunk — Blade Runner color grading, gritty and alive. Men and women building together, 80s styling: stonewashed jeans, band t-shirts, leather jackets with patches, wire-rimmed glasses. Not a classroom. Not a cozy workshop. A place where things get made.

Daniel doesn't join a classroom. He builds in the Garage.

The founding cohort = **The Original Garage Crew**. That's a badge worth having.

### The Narrative Hook: The Referral

Daniel was sent here by someone who came through the Garage and got the job he wanted. He didn't stumble in — a peer he respects vouched for it. He chose to show up. That choice is the first evidence of his judgment.

Soumya runs the Garage. She opens the door. She explains the deal: complete all 7 stations, build something real, leave with proof you can ship. Her videos are the through-line narrative — not instructional content, but the Garage owner briefing Daniel before each station.

### The NPC Cast: Key Holders

Each station has one NPC — a fictional retro tech pioneer working at their own workbench. The NPC is the **key holder**: encouraging and optimistic, but Daniel must submit his artifact to receive the key to the next station. Verification feels like handing something to someone who was waiting for it — not a cold API check.

| Station | NPC | Gender | Role | Voice |
|---|---|---|---|---|
| L1 — Environment | **Dot** | F | Has set up more workstations than she can count. Patient, warm, nothing surprises her. | "Let's get you set up right. No rush." |
| L2 — Idea & PRD | **Jean** | M | Sharp strategist. Won't let a half-baked idea through. Reviews vision doc and PRD before touching the key. | Precise. Direct. Asks the question Daniel hoped he wouldn't. |
| L3 — UI Prototype | **Carol** | F | Visual thinker. Cares what things look and feel like — but pragmatic. This is a prototype, not a masterpiece. | Encouraging, grounded. |
| L4 — Scaffold & Build Plan | **Gordon** | M | Lays foundations. Methodical. Every great build in the Garage started at his bench. | Calm. "Every great thing starts here." |
| L5 — Tech Design | **Grace** | F | Makes complex systems legible. The one who knows how everything connects. Named after the woman who coined "debugging." | Dissolves complexity without dumbing it down. |
| L6 — Build & Test | **Ken** | M | Where things actually get made. Demanding, fair, doesn't accept "it should work." | "Show me it works." |
| L7 — Ship | **Ada** | F | The most ceremonial pioneer. Opens the door to the world when Daniel ships. Named after the first programmer. | Quiet. Deliberate. The moment matters. |

Gender split: 4 women (Dot, Carol, Grace, Ada), 3 men (Jean, Gordon, Ken). Men and women working side by side throughout the Garage.

### The Fear Arc

Each station has a specific fear Daniel carries into it. The completion beat should close that fear — not by celebrating it, but by naming what just became true.

| Station | Daniel's fear | Completion beat principle |
|---|---|---|
| L1 | "I've never used a terminal. I'll break something." | Name the concrete setup — not the achievement. Decided line: *"Most PMs never open a terminal. Yours is set up."* |
| L2 | "What if my idea is stupid? What if I pick wrong." | Surface his PRD link. His decision is on record. |
| L3 | "I have no design skills. It'll look like a mess." | Show the committed prototype file. It's real. |
| L4 | "I don't know what scaffolding means. I'll be staring at a blank terminal." | Show his repo URL. The scaffold exists. |
| L5 | "System architecture is what I failed in the interview. I still don't understand it." | Surface his TECHNICAL_DESIGN.md. He wrote it. |
| L6 | "What if Claude produces broken code and I can't tell?" | Every test green, plus a preview URL anyone can open. The test is the definition of done; the URL proves it runs. |
| L7 | "What if it breaks right after I deploy? What if it wasn't really live?" | Surface his Vercel URL. He submitted it. It's his. |

### Completion Beat Design

Every completion screen: lead with the artifact (his URL, his file, his work), then one line of narrative copy that names what became true — without prescribing the emotion. The copy closes the fear without celebrating it.

Formula: **credential first, then one factual line that names the gap just closed.**

Avoid: adjectives about how hard it was, celebration language, telling Daniel how to feel. Also avoid role-specific language ("PMs have always...", "non-technical PMs") — the user may be a UX designer, researcher, strategist, or founder. Name the behaviour or fear instead of the role.

**Decided completion beats:**

| Level | Beat |
|---|---|
| L1 | "Most people never open a terminal. Yours is set up." |
| L2 | "Most PRDs live in Confluence. Yours lives in your repo. One of those your tools can actually use." |
| L3 | "Most prototypes live in Figma. Yours lives in your repo — and it's about to shape what you build." |
| L4 | "The terminal didn't break. You have a running scaffold and a build plan informed by your prototype. That's further than most ever get." |
| L5 | "You wrote the system before you wrote the code. That's the order most builds never get right." |
| L6 | "Every test green. And it's running on a URL you can send a stranger. That's twice you proved it works." |
| L7 | "A live URL. You opened it in a fresh browser, tried to break it, and it held. That's what 'live' means." |

### Onboarding

**Decided flow (May 2026):** Exterior → Game Intro → Stripe Checkout → [Stripe success page] → [magic link email] → Onboarding → Station Map → Quest.

The Exterior is the cold entry point — the garage door image with Soumya's narrative copy. Daniel has already been warmed up by the upstream productmanagerproblems.com landing page. He taps "Enter" to proceed.

**Game Intro** is the pre-payment screen. It carries the selling work: explains the quest structure, the dogfooding proof, and what Daniel walks away with. Text + video combo. Video is optional — Daniel may decide based on text alone. CTA: "Pay Once to Enter" → Stripe checkout.

After payment, Stripe redirects to a `/pay/success` page. This page does one thing: tells Daniel to close the tab and check his email. The Stripe webhook fires simultaneously, creates his `users` row, seeds his quest progress, generates a magic link via Supabase admin API, and sends it via Resend from Soumya's address.

Daniel clicks the magic link and lands on **Onboarding** — the post-payment orientation screen. This is the proper lay of the land: Soumya's dialogue card, full walkthrough of all 7 stations, what he'll build, what he'll walk away with. He watches (or reads) before taking a single step. CTA: "Enter" → Station Map.

Return visits (onboardingSeen flag set) skip both Exterior and Onboarding and land directly on the Station Map.

This means Daniel enters L1 with full context. No surprises across the journey. The walkthrough content on the Onboarding screen is a key production artifact — Soumya records it once, it plays for every cohort member.

### Tutorial & Scene Videos

Three video categories live across the journey:

1. **Workbench Soumya intros (V0)** — one per level, ~1 min face-on-camera Soumya. Standalone clip displayed above the tutorial list at each station. Frames the level, names the fear, sets time expectation, carries a real per-level dogfooding beat, hands off to the station's NPC by name.
2. **Workbench tutorials (V1–V5)** — per-level, optional, available at each station while Daniel is working through it. **Pure screencast** — terminal, browser, the action on screen. Narrated by that level's NPC in their ElevenLabs voice, not Soumya. The NPC carries the demo through voice; the screen shows the action. No portrait or overlay during the demo.
3. **Scene videos** — Game Intro, Onboarding, Soumya Final, Bonus. Face-on-camera Soumya — selling and ceremonial work where her presence is doing the job. Unchanged.

Workbench tutorials are character-driven station experiences: Dot narrates L1, Jean narrates L2, Carol L3, Gordon L4, Grace L5, Ken L6, Ada L7. Daniel hears the same NPC at the dialogue card AND throughout the tutorials at that station. Soumya appears only in the V0 intro per level (and across the scene videos). The Content Layer config (Module 4) maps stations to V0 and tutorial video URLs; scene video URLs live alongside the scene components.

See [ADR-0001](./adr/0001-npc-voice-narrates-workbench-tutorials.md) for the decision record and considered alternatives.

#### Workbench Soumya intros (V0)

Standalone Soumya-on-camera clip at the top of each station's workbench, above the tutorial list. Target ~1 min, flexes 45–90 seconds based on what the level needs to carry.

**Pattern across all 7 levels:** frame the level → name the fear → time expectation → dogfooding beat (real, per-level) → hand off to NPC by name.

| Level | NPC handoff | Dogfooding beat |
|---|---|---|
| L1 | "Dot is at the bench. She'll walk you through it." | **TBD** — Soumya's real L1 story (light "this whole Garage was built with what you're about to install" works as a placeholder) |
| L2 | "Jean is at the bench. He'll walk you through it." | **TBD** — Soumya's real L2 story |
| L3 | "Carol is at the bench. She'll walk you through it." | "I jumbled prototype, design, and build when I made this. The prototype gate is the antidote — and putting it before `/to-issues` means your build plan is shaped by real screens, not abstract user stories." |
| L4 | "Gordon is at the bench. He'll walk you through it." | **TBD** — Soumya's real L4 story (scaffolding + build plan from prototype-informed PRD) |
| L5 | "Grace is at the bench. She'll walk you through it." | "I missed updating the issues at L5. Don't skip the chain — L6 starts from these." |
| L6 | "Ken is at the bench. He doesn't waste words. Show him you're ready to build." | L6-V0 is the double-duty video — carries the living-doc principle (cascade diagram + decision tree, with slide cut-ins) as well as L6 framing. Dogfooding beat: *"my own L6 was haphazard — and where I went wrong was being too hands-off. The loop plus staying in the driver's seat is the antidote."* The driver's-seat lesson lands in full at L6-V3. |
| L7 | "Ada is at the bench. She'll walk you through it." | Dogfooding beat: *"I shipped, then a bug bash found 12 things broken in the live product. That's not failure — that's the job the moment it's real."* (See [ADR 0004](adr/0004-release-process.md).) |

V0 script writing is partially blocked on a content-gathering pass — Soumya's real lived experience at L1, L2, L4 needs to be captured before those scripts can be written with a real dogfooding beat. (L3 filled — the "prototype-before-build-plan" lesson. L5 filled — the "I missed updating issues at L5" lesson. L6 filled — "haphazard build; I was too hands-off" → the driver's-seat lesson (L6-V3), plus the living-doc principle in L6-V0. L7 filled — the post-ship bug bash, 12 issues, see ADR 0004.)

#### Workbench tutorials (V1–V5)

2–5 short videos per station. Not required to advance; Daniel chooses to watch them. Available any time while a station is active. All videos shown upfront in step order — not gated sequentially.

**Format:** pure screencast (terminal, browser, the action on screen). The level's NPC narrates in ElevenLabs voice. No portrait, no overlay during the demo — the screencast is the demo; the NPC is the carrying voice.

**Opening pattern:** V0 carries the framing, so V1 opens with a one-beat acknowledgement + action ("Right, let's get you set up. Open claude.ai/code…"), per-NPC signature. V2–V5 anchor to the previous step + action ("Got Claude installed? Good. Now GitHub.") — no re-greeting. Within-level continuity assumes Daniel is still at the same bench.

Per-NPC opener signature for V1:

| NPC | Level | Signature opener |
|---|---|---|
| Dot | L1 | "Right, let's get you set up." (warm, unhurried) |
| Jean | L2 | "Good. Down to business." (precise, direct) |
| Carol | L3 | "OK, let's see what we're making." (visual, encouraging) |
| Gordon | L4 | "Right. Foundations first." (methodical) |
| Grace | L5 | "Let's draw the system." (clarifying) |
| Ken | L6 | "Alright. Build time." (demanding, ready) |
| Ada | L7 | "Let's begin." (quiet, ceremonial) |

**Voice production:** each NPC has one ElevenLabs voice clone with **two presets** — a *dialogue* preset for dialogue card lines (high dynamic range, emotional peaks) and a *tutorial* preset for narration (sustained, even-paced, didactic). 7 NPCs × 2 presets + Soumya's clone for V0 = **15 voice configurations total**.

Total ~27 NPC tutorial videos + 7 Soumya V0s = **34 video files across the 7 stations** (L6 grew from 4 → 5 NPC videos in the 2026-07-05 L6/L7 revision; the L6 Loom step was removed and the single Loom now lives at Bonus). URLs slot into the `video` field on each step in `content/levels.ts` as they are recorded. One V0 (L6) is a double-duty video — Soumya face-on-camera with slide cut-ins for the cascade diagram and decision tree (living-doc principle) — heavier than other V0s (~3:30 vs ~1:00–1:30 elsewhere). See `docs/video-scripts/l6-v0-intro.md` for the format note.

**Full recording plan (V1–V5 — NPC-narrated; framing moved to V0):**

| Level | Title | Key messages |
|---|---|---|
| L1 | Installing Claude Code | • Open: "Welcome to L1. This level is just setup. No coding." <br>• The terminal fear: most people never open one — today you will. <br>• Time expectation: ~30 minutes if nothing goes wrong. <br>• Go to claude.ai/code — download for your OS (Mac or Windows). <br>• Sign in with Anthropic account; Pro recommended. <br>• Walk through installer + first-launch auth on screen. <br>• Verify with `claude --version`. <br>• L1's win is having the tools the rest of the quest depends on. |
| L1 | Creating your GitHub account | • Why GitHub: where your repo lives, what hiring managers see, the spine of the rest of the quest. <br>• Sign up at github.com. <br>• The professional-username gotcha — this is what people see. <br>• Email + password vs GitHub OAuth — pick what you'll remember. <br>• Verify the account by logging in once. |
| L1 | Installing the gh CLI & authenticating | • Why gh CLI: pushes code from the terminal without opening a browser every time — you'll feel the difference at L4. <br>• Claude-native install: ask Claude to install the gh CLI and authenticate you; Claude picks the right method (Homebrew on Mac, winget on Windows) and runs it. <br>• Claude runs `gh auth login`, then hands off the identity step — a browser opens, you sign in and paste the one-time code Claude printed. <br>• The durable lesson: Claude does the install grunt-work, you do the identity work (recurs at L7 Vercel auth). <br>• Verify by asking Claude to run `gh auth status`. |
| L1 | Installing your quest skills | • Skills = Claude Code extensions that add `/commands`. <br>• The resources repo: github.com/soumyashuklaw/product-builder-quest-resources. <br>• Progressive install: skills install at the level they're first needed, not all upfront. <br>• Paste the resources repo URL into Claude Code, ask it to install. <br>• Walk through the install on screen. <br>• Skills are credited to original authors (Matt Pocock, Garry Tan). |
| L2 | Installing L2 skills + picking your idea | • Open: "Welcome to L2. This is where you decide what you're building." <br>• L2 framing: pressure-test before you commit — cheap stage. <br>• The "what if my idea is stupid" fear — better to find out now than after writing a PRD. <br>• Install office-hours, grill-with-docs, to-prd skills via the resources repo. <br>• Choose your idea: browse the ideas repo (5 scoped briefs) OR bring your own. <br>• Either path works — you need something concrete before /office-hours. |
| L2 | Running /office-hours live | • Run /office-hours in Claude Code. <br>• The 6 forcing questions: who wants it, what they do today, specific user, smallest version, what surprised you, why now. <br>• Demo answering one or two seriously — show actual depth. <br>• The trap: shallow answers produce shallow briefs. The skill won't catch this; you have to. <br>• Output: client brief committed to your repo. <br>• Compare to the platform's own brief (linked in the workbench). |
| L2 | /grill-with-docs in action | • Run /grill-with-docs against your brief. <br>• The skill drills your terminology — every key term gets a precise definition. <br>• Don't accept the first definition. Iterate until each term means one thing. <br>• Output: CONTEXT.md committed to your repo. <br>• Why this matters: every AI tool from here reads CONTEXT.md. <br>• It's a living doc — you'll update it as the product evolves. |
| L2 | /to-prd: brief + CONTEXT → PRD.md | • Run /to-prd. <br>• Skill produces structured PRD.md from your brief + CONTEXT.md. <br>• Walk through the PRD shape: problem, solution, user stories, implementation, testing, scope. <br>• Why .md in a repo, not Confluence: AI tools have to read it to build with you. <br>• PRD.md lives at the root. It's the source of truth. <br>• Submit the GitHub URL — your L2 artifact. |
| L3 | Installing prototype skill + generating your prototype | • Install prototype skill via the resources repo. <br>• Run /prototype against your PRD.md — tell it explicitly. <br>• Static HTML constraint forces clarity — no fake working data, no framework crutches. <br>• Output: ONE HTML file with switchable screen variants. Open it in browser, no dev server. <br>• Why prototype before scaffold: code chases a moving UI = constant refactoring, expensive in time and tokens. |
| L3 | Iterating with Claude (cheap rework) | • Click through every screen. <br>• Push back: "make this screen show X", "add a screen for Y", "this flow is confusing." <br>• Don't aim for done — aim for "I can explain my flow to someone." <br>• Stop when clicking through tells the story you want users to live. <br>• Pixel perfect is a trap. The flow is what you're committing. |
| L3 | Updating PRD from prototype + committing both | • The prototype just told you what your PRD missed. Now update PRD.md to match. <br>• Ask Claude: re-read PRD.md against the prototype, surface gaps, fill them in. <br>• Walk through what shifted — new screens, new flows, new edge cases. <br>• Commit both prototype.html and the updated PRD.md. <br>• Why: L4's /to-issues will run against this PRD. Richer PRD = richer issues = cleaner build at L6. <br>• Submit the prototype URL — your L3 artifact. The PRD update flows into L4. |
| L4 | Installing L4 skills + scaffolding your project | • Install to-issues and zoom-out skills via the resources repo. <br>• zoom-out is a have-it-ready tool — mention briefly, no dedicated video. <br>• The scaffold prompt: "Read my updated PRD.md and scaffold a Next.js project for this product." <br>• Realistic expectations: may take 2-3 tries. Push back if it doesn't match the PRD. <br>• Definition of done: `npm run dev` works in your browser. <br>• Why Next.js: well-supported, Vercel-deployable, what we use. |
| L4 | Iterating the scaffold (push back when it drifts) | • The first scaffold may miss screens or routes the PRD describes. <br>• Walk through what to check: pages match prototype screens, routes match navigation, components exist for the major surfaces. <br>• Push back specifically: "this scaffold is missing the X screen — re-do that part." <br>• Iterate until npm run dev shows a structure that matches the prototype's flow. <br>• 2-3 passes is normal. |
| L4 | Pushing safely (gitignore, .env.local) | • Single biggest first-time mistake: committing secrets. <br>• What goes in .env.local: API keys, database URLs, anything sensitive. <br>• Ask Claude to verify .gitignore protects secrets before push. <br>• Claude-native: ask Claude to `gh repo create` and push the scaffold. Daniel verifies. <br>• Push must happen before /to-issues — the next video publishes to GitHub issues, which needs the repo to exist. |
| L4 | /to-issues: PRD → GitHub issues | • Run /to-issues — tell it to use PRD.md explicitly (skill-discovery gotcha). <br>• Skill quizzes you on granularity, dependencies, HITL/AFK split. Iterate until breakdown feels right. <br>• Issues published to GitHub in dependency order. <br>• Each issue is a tracer-bullet vertical slice — independently buildable, demoable. <br>• You'll enrich each at L5 — that's the chain. <br>• Submit the issues URL — your L4 artifact. |
| L5 | Surfacing architectural decisions (plain Claude) | • No skill at L5 — greenfield design is a fluid contextual job, plain Claude territory. <br>• Ask Claude to read PRD.md, CONTEXT.md, prototype.html, and the scaffold — surface the architectural decisions Daniel needs to make. <br>• Output is a list of decisions, not answers. Data model? Auth approach? State management? API shape? AI provider? Where deep modules live? <br>• Daniel decides. Push back on Claude's defaults. "Why this and not that?" <br>• This is the only step that distinguishes a designed system from one that just happens. |
| L5 | Writing TECHNICAL_DESIGN.md — the shape and sections | • Ask Claude to draft TECHNICAL_DESIGN.md from the decisions in V1. <br>• The shape: high-level architecture → data model → key flows → integrations → open questions. <br>• Each section's job. <br>• This platform's Technical Design (linked) is the shape reference. <br>• Common mistake: skipping the flows section. Build is painful without it. |
| L5 | Updating your L4 issues with implementation detail | • This is the step Soumya missed when she built the platform. Don't skip it. <br>• Ask Claude to re-read each open issue against TECHNICAL_DESIGN.md. <br>• For each: append data model touches, API contracts, third-party calls, edge cases. <br>• Why: L6 starts from these issues. Richer issues = cleaner L6. <br>• Demo on a real issue. <br>• Then commit TECHNICAL_DESIGN.md and submit the URL — your L5 artifact. |
| L6 | Installing L6 skills + connecting Vercel + the build loop | • Open: Ken's signature *"Alright. Build time."* <br>• Install 3 skills: triage, tdd, diagnose. <br>• Connect Vercel + GitHub now — every branch gets a preview URL, so you see your product on the internet while you build (preview ≠ shipping; production is L7). <br>• The loop: triage → tdd → build → diagnose-if-stuck → clean → close. Run it per issue until every issue is closed. <br>• Brief living-doc reminder (Ken's version — repetition by design). <br>• Per issue = one session. Don't marathon L6. |
| L6 | /triage and /tdd + cleanup beat | • Run /triage — Claude picks the next issue in dependency order, not what's fun. <br>• Run /tdd on the chosen issue. Show the failing test (red). <br>• Ask Claude to implement against the test. Watch it go green. <br>• TDD is the answer to "what if Claude produces broken code and I can't tell" — the test is the definition of broken. <br>• Cleanup beat: ask Claude to review the diff for cruft (duplications, dead code, collapsible logic). Plain Claude — no skill. Cruft compounds across the build if you skip this. |
| L6 | Stay in the driver's seat | • The lived lesson: where I went wrong was being too hands-off. <br>• Don't use auto mode at this stage — understanding every decision is the point. <br>• Even if you don't read code, ask Claude to explain it in plain English. Ask your "dumb" questions — no one's judging. <br>• Ask for an implementation plan on every issue before it builds. <br>• Pressure-test the assumptions Claude is making behind the scenes — you'll save it from wrong paths it was about to take. <br>• This is slow. This is where the real learning happens. |
| L6 | When it gets unwieldy: /diagnose + audit the codebase | • Symptom: same error, slightly different prompts, no progress, burning context. <br>• Run /diagnose — it forces a systematic debug: read error → hypothesis → test → narrow. Walk through a real example. <br>• When the whole thing feels tangled, ask Claude to audit one dimension — user states, the state machine, access paths, how a page is structured — then READ the report and ask questions about it. <br>• Living-doc reinforcement: if you still can't unstick, the answer may be upstream — has the tech design drifted? Update the doc first, then the code. |
| L6 | Database changes + deploy hygiene | • Schema changes happen — ask Claude for the exact SQL to run in the Supabase editor. <br>• Keep CI green and a smoke test passing as you go; Claude can set these up. <br>• Until you have users, deploy previews freely — low ceremony, but never on red. <br>• Every closed issue = a cleaner preview URL. When every issue is closed and every test is green, your L6 artifact is that preview URL. Submit it. |
| L7 | Declaring it shipped: promote to production | • Open: Ada, quiet, ceremonial — "Let's begin." <br>• L7 is your call, not ours — you decide when it's world-ready. <br>• Promote to production (merge to main → Vercel production build). Watch the build log; if it fails, read the error, fix, push again. <br>• Optional: buy a custom domain right in Vercel (easy) — or keep the vercel.app URL. Your product, your choice. <br>• Env vars: make sure production has what it needs — swap test keys for prod keys only if you have them (most first products don't). |
| L7 | End-to-end test + bug bash | • Open your live URL in a fresh browser / incognito — stale auth and cache in your dev browser will lie to you. <br>• Walk the whole flow a real user would take, end to end. <br>• Now try to break it — bad inputs, back button, refresh mid-flow, the edge cases. Write down every bug. <br>• This is normal: when I shipped this platform, a bug bash found 12 broken things. Finding them is the job now. |
| L7 | Polish: fix the list, redeploy | • Triage the bug list from the bash. <br>• Fix on a branch, verify on its preview URL, then promote. <br>• The product gets tighter with each pass. <br>• Fresh-browser verify again — does it hold? |
| L7 | Your maintenance mindset from here + submit | • You've shipped once. Real products stay alive by shipping continuously. <br>• The shape (conceptual, not a setup task): feature branch → preview URL → CI green → merge to production → rollback if it degrades. <br>• You don't build this now — first product, no users yet. Just know what it looks like for when users arrive (a future course goes hands-on). <br>• Submit your production URL — your L7 artifact. Ada opens the door. |

#### Scene Videos

Face-on-camera throughout — Soumya's presence is doing selling and ceremonial work here, not just instructional. The Game Intro text on the page must stand alone (per the scene flow decision: "Video is optional — Daniel may decide based on text alone"); the video supplements.

| Scene | Title | Key messages |
|---|---|---|
| Game Intro | What you'll build in the Garage | • Open with the hook: "You learn to build by building." Name the dead-end of courses, certs, tutorials. <br>• What the Garage is: 7 stations where you build and ship a real product end-to-end. Not a course. Not a tutorial. <br>• The arc in 30 seconds: environment → idea → prototype → scaffold → design → build → ship. Each station ends with a verifiable artifact. <br>• What you walk out with: a live Vercel URL, a GitHub repo with commits, a Loom of you using your own product. <br>• Dogfooding + anti-Lovable beat: built using the same method, on the same stack — Claude Code, GitHub, Vercel, Supabase. Not Lovable. Not Replit. Not v0. Those abstract away the parts that matter; the skills don't transfer to a real codebase. <br>• Time commitment: 8-10 hours, self-paced. <br>• Pricing: $79 for the founding cohort. After June 30, it goes up. <br>• CTA pointer: "The button below takes you to Stripe. Pay once, magic link in your inbox." <br>• Full script: `docs/video-scripts/scene-game-intro.md`. |
| Onboarding | Welcome inside the Garage | • You're in. Door's closed behind you. <br>• Quick re-tour: 1980s underground hacker garage, 7 stations, 7 NPCs, one quest. <br>• Walk through each station in 20-30 seconds each: name the NPC, the artifact, the fear it closes. L1 (Dot, environment) → L7 (Ada, ship). <br>• What you'll walk out with: live URL, GitHub repo, Loom demo. Same three things mentioned before payment — now they're yours to build. <br>• The rhythm: self-paced, 8-10 hours total. Most finish in a week. <br>• The Crew on Slack — you're not alone in here. Ask anything. <br>• Reading the Station Map: completed benches glow, active pulses, locked are dim. <br>• Hand-off: Dot is waiting at L1. Click Enter when you're ready. |
| Soumya Final | You shipped. | • Lead with the credential: name the live URL just submitted. <br>• The line: "You said you'd never shipped anything. That was before this week." <br>• Name what's changed: the person walking out the back of the Garage is not the person who walked in the front. <br>• The Referral closes here — you can send someone else through now. That's how the Garage continues. <br>• Pointer to bonus: one more step. Ada doesn't need it. Hiring managers do. <br>• Tone: quiet, deliberate. Not celebratory. The moment carries itself. |
| Bonus | The polish lap (for hiring managers) | • You shipped and verified it live at L7. This Loom is the polished demo for hiring managers. <br>• Different artifact: tighter script, cleaner narration, different audience. <br>• Tips: under 5 minutes, lead with the problem you solve, show the product solving it, end with "this is live at [your URL]." <br>• Submit to the cohort playlist — your demo joins everyone else's. You see what other founding members built. <br>• Optional office hours: groups of 6 with Soumya, live feedback on the product and the demo. <br>• Closing: the polish lap is optional. The founding crew does it. That's what founding crew means. |

**Quest skills resources repo:** A public GitHub repo (`product-builder-quest-resources`) at `github.com/soumyashuklaw/product-builder-quest-resources`. Contains two folders: `skills/` (Claude Code skills, credited to original authors) and `ideas/` (5 scoped product briefs for L2). Skills are installed **progressively** — at the level where they are first needed, not all upfront in L1. Each level's workbench includes exact resource links; Daniel pastes the link into Claude Code and asks it to install.

Skills and the levels they are first installed:

| Skill | First installed | Source |
|---|---|---|
| `office-hours` | L2 | Garry Tan / gstack |
| `grill-with-docs` | L2 | Matt Pocock / skills |
| `to-prd` | L2 | Matt Pocock / skills |
| `prototype` | L3 | Matt Pocock / skills |
| `to-issues` | L4 | Matt Pocock / skills |
| `zoom-out` | L4 | Matt Pocock / skills |
| `triage` | L6 | Matt Pocock / skills |
| `tdd` | L6 | Matt Pocock / skills |
| `diagnose` | L6 | Matt Pocock / skills |

Note: `idea-validator` removed — superseded by `/office-hours` (Startup mode), which covers the same pressure-testing function with a richer YC-style framework.

### NPC Interaction Format

**Dialogue card** — each station shows the NPC's portrait, scripted lines, and a submission form below. Static, characterful, cheap to build. The retro terminal visual treatment (CRT screen, amber glow) wraps the card without adding interaction complexity. NPC lines are scripted — not AI-generated — so the voice stays consistent across every Daniel who comes through.

Three states per NPC:
- **Waiting** — NPC at their workbench, briefing Daniel on what the station requires
- **Reviewing** — Daniel has submitted; NPC acknowledges receipt ("Got it. Let me check.")
- **Unlocking** — Verification passed; NPC hands the key with the completion line

**Voice**: Each NPC state has a short voice recording via ElevenLabs. One stock voice per NPC character, consistent across all users. ~30 recordings total across 7 NPCs (3 states × ~4 lines). Soumya's dialogue card uses her real voice or an ElevenLabs clone.

**Portraits**: All NPCs (Dot, Jean, Gordon, Carol, Grace, Ken, Ada) and Soumya have Midjourney-generated bust portraits, consistent art direction across all 8 characters: 80s underground hacker garage, neon cyan and magenta rim lighting, green phosphor screen glow, `--ar 2:3 --style raw --v 6.1`. Each portrait is a close-up at the NPC's workbench — their station's tools and screen visible behind them. Soumya has two representations: illustrated portrait for her dialogue card in the UI, and real on-camera presence in level videos. The distinction is intentional — the card is the Garage owner character; the video is the real founder.

### Station Map

The Station Map is Daniel's first moment of orientation — a narrative beat as much as a navigation screen. It shows the full Garage: all 7 workbenches, the NPCs, the arc. Completed benches glow amber. The active bench pulses. Locked benches are dim. Ada's bench at the back is visible from day one — the ship station is earned, not discovered. That visibility is the pull.

This is also the moment Soumya's narration lands: this is what the identity shift looks like. Seven stations. The person who walks out the back is not the person who walked in the front. The map makes the whole arc visible before Daniel takes a single step.

**Technical architecture**: The Station Map (and every other Garage scene) is built as two layers — a Midjourney-generated raster image as the background, with a transparent SVG overlay handling all interactivity: clickable bench zones, animated glows, level labels, state indicators. This approach keeps the art hyper-realistic and the interactivity clean without coupling them.

Side quest workbenches occupy the corners of the Garage — always visible in the raster image, locked until relevant main quest progress is made. The SVG overlay dims and unlocks them independently.

### Side Quests

Four types of optional workbenches in the Garage corners, visible from day one but locked. Unlock sequentially — each side quest workbench unlocks after the preceding main station completes. Timing is intentional: the side quest deepens what Daniel just did while it's still live in his mind. Side quests do not gate main quest progression.

- **Tech deep dive** — optional theory surfaced at the moment it's relevant (system design patterns, API concepts, data architecture)
- **Agents & harness deep dive** — Claude Code agents and skill harness in depth, for users who want to go further with AI tooling
- **Tool mastery** — Supabase, GitHub, Vercel in depth beyond what the main quest requires
- **Interview prep** — the last mile: Daniel built something, now he needs to talk about it in a technical interview. Coaches him on how to describe his architecture, decisions, and tradeoffs in the room where he failed before

### Visual Design & Scene Architecture

#### Scene Flow

The full user journey has two phases: pre-quest and in-quest. First-time flow:

**Exterior → Game Intro → Stripe Checkout → [magic link email] → Onboarding → Station Map → (per-level loop below)**

Return visit flow (onboardingSeen flag set): lands directly on **Station Map**.

**Pre-quest scenes (first visit only):**

1. **Exterior** — Cold entry point. Soumya's narrative copy over the garage door image. "Enter" CTA. Sets the Garage world before Daniel commits to anything.
2. **Game Intro** — Pre-payment selling screen. Text + video combo explaining the quest structure, dogfooding proof, and artifact output. "Pay Once to Enter" CTA → Stripe checkout.
3. **Stripe success page (`/pay/success`)** — Stripe-hosted redirect target. One message: close this tab and check your email. Not a scene in the quest UI.
4. **Onboarding** — Post-payment arrival screen reached via magic link. Lay of the land: all 7 stations, what Daniel will build, what he walks away with. Soumya's dialogue card + walkthrough content. "Enter" CTA → Station Map. Seen once; return visits skip to Station Map.

**In-quest scenes (repeat loop):**

5. **Station Map** — Full Garage visible. All 7 benches and NPCs. Completed benches glow. Active bench pulses. The identity arc is visible at all times.
6. **Level Intro** — Close-up of the active NPC's workbench. Bench surface, tools, screen. NPC portrait in frame. Transition beat before the CRT workbench screen.
7. **Workbench (CRT Screen)** — The active level experience. Dark background, amber phosphor, scanline overlay, monospace font. NPC dialogue as terminal prompt. Submission form. Tutorial videos embedded.
8. **Return to Station Map** — After level completion, Daniel returns to the Station Map. The just-completed bench now glows. The next bench activates.

#### Interactive Architecture

Every Garage scene uses a two-layer stack:

- **Layer 1 (background)**: Midjourney-generated raster image — hyper-realistic 80s cyberpunk garage art. Static. Not part of the DOM interaction model.
- **Layer 2 (overlay)**: Transparent SVG absolutely positioned over the image. Owns all interactivity: clickable zones, animated glows, state indicators, label text. SVG coordinates mapped to percentage-based positions so the overlay scales with the image.

This approach keeps art direction and interaction code completely decoupled. Art changes never touch code; interaction changes never touch art.

#### Midjourney Art Inventory

18 images cover the full visual system. All generated with consistent art direction: 1980s underground hacker garage, neon cyan and magenta tube lights, green phosphor CRT screens, concrete walls, exposed conduit, men and women building together. `--style raw --v 6.1`.

| # | Scene | Crop / Ratio | Notes |
|---|---|---|---|
| 1 | Exterior — Soumya at garage door | 16:9 | Soumya character outside, gate visible |
| 2 | Station Map — full Garage interior | 16:9 | Entry POV, all 7 benches visible |
| 3 | Station Map — alternate (late cohort state) | 16:9 | More benches lit, fuller energy |
| 4–10 | Level Intro — close-up of each NPC's bench (L1–L7) | 16:9 | One per station, bench surface + tools |
| 11–17 | NPC Portrait — bust shot of each NPC (L1–L7) | 2:3 | For dialogue cards |
| 18 | Soumya Portrait — bust shot | 2:3 | For onboarding and final completion card |

The CRT Workbench screen (scene 4 in the flow) is pure CSS — no Midjourney image needed. The amber phosphor aesthetic renders entirely in code.

---

## User Stories

### Landing Page

1. As a visitor, I want the headline to name the fundamental claim ("you learn to build by building"), so that I immediately know this is different from every course I've seen.
2. As a visitor, I want to see precisely what I'll walk away with (a live URL, a GitHub repo, a Loom demo), so that I can evaluate whether $79 is worth it before reading further.
3. As a visitor, I want to see the specific fear at each of the 7 levels and what becomes true after completing it, so that I can visualise my own transformation across the arc.
4. As a visitor, I want to see that the platform itself was built using the exact methodology I'll use in the quest, so that I trust the method produces real artifacts.
5. As a visitor, I want to see the founding cohort pricing with a specific deadline ($79 until June 30, $149 from July 1), so that I understand the urgency without feeling manipulated.
6. As a visitor, I want a single CTA that takes me directly to payment, so that I can buy without navigating a complex flow.
7. As a returning paid user who lands on the quest page, I want to be redirected to my quest, so that I don't see the marketing page again.

### Onboarding & Access

8. As a visitor, I want to arrive at the Exterior and feel like I've found somewhere real before I've committed anything, so that the Garage world is my first impression — not a marketing page.
9. As a visitor on the Game Intro screen, I want to understand what I'll build and what I'll walk away with before paying, so that I can make an informed decision without needing to watch a video.
10. As a visitor, I want a single "Pay Once to Enter" CTA that takes me directly to Stripe, so that I can pay without navigating a complex flow.
11. As a paying user, I want to receive a magic link email immediately after payment, so that I can access the Garage without creating a password.
12. As a paying user clicking the magic link, I want to land on the Onboarding screen — not the Station Map — so that I get a full lay of the land before taking my first step.
13. As a paying user who has completed Onboarding, I want return visits to land directly on the Station Map, so that I can pick up where I left off without re-watching the intro.
14. As a paying user, I want my quest to be seeded and ready the moment I arrive on the Onboarding screen, so that I can enter L1 immediately after watching.

### Quest Progression

6. As a user, I want to see a locked linear level map, so that I know exactly where I am and what comes next.
7. As a user, I want each level to be locked until the previous one is complete, so that I build skills in the right order.
8. As a user, I want to see a clear "Quest Complete" prompt at each level, so that I know exactly what action I need to take to advance.
9. As a user, I want the completion mechanic to be a real action (not a quiz), so that advancing feels earned.
10. As a user, I want to see my completed levels clearly marked, so that I feel a sense of progress.

### Level 1 — Environment

11. As a user, I want step-by-step written instructions in the mission panel to guide me through environment setup, so that I can complete L1 without prior technical experience.
12. As a user, I want guidance to create a GitHub account as part of Level 1, so that I have the prerequisite in place before I need it in later levels.
13. As a user, I want guidance to install the GitHub CLI and authenticate it during Level 1, so that I can push code from the terminal without friction when I reach L4.
14. As a user, I want each station to tell me which skills to install when I get there — by pasting the resources repo URL into Claude and naming the skill — so that I install progressively, in context, rather than managing the full kit upfront.
15. As a user, I want to submit my GitHub username to complete Level 1, so that my profile is on record and I can move to the next level.

### Level 2 — Idea & PRD

16. As a user, I want to choose from a curated ideas repo (5 scoped product briefs) or bring my own concept, so that I have a concrete idea before any design work begins.
17. As a user, I want to run `/office-hours` against my idea to produce a client brief — a one-pager covering problem, demand evidence, target user, approaches considered, and open questions — so that my concept is pressure-tested before I design anything.
18. As a user, I want to run `/grill-with-docs` on my client brief, so that my terminology and domain model are sharp and a CONTEXT.md is committed to my repo.
19. As a user, I want to run `/to-prd` to convert my brief and CONTEXT.md into a committed PRD.md, so that my product decision is documented in GitHub — where my AI tools can read it — not in Google Docs or Confluence.

**L2 flow:** Install skills (office-hours, grill-with-docs, to-prd) → choose idea → run /office-hours → run /grill-with-docs → run /to-prd → submit PRD GitHub URL.

**L2 completion beat:** "Traditional PM: PRD in Confluence. You: PRD.md in a repo. One of those your tools can actually use."

### Level 3 — UI Prototype

20. As a user, I want to run `/prototype` in Claude Code against my PRD.md to generate a static HTML file with all my key screens as switchable variants, so that I define my full user flow before writing any product code.
21. As a user, I want to iterate the prototype with Claude — clicking through screens, pushing back, adding flows I missed — so that the click-through tells the story I want users to live.
22. As a user, I want to update my PRD.md against what the prototype taught me — new screens, new flows, edge cases the brief missed — so that my build plan at L4 is shaped by real screens, not abstract user stories.
23. As a user, I want to commit both the prototype HTML and the updated PRD to my GitHub repo and submit the prototype blob URL, so that my design decisions are on record before the scaffold phase begins.

**L3 design principle:** The prototype gate exists to prevent build-and-prototype happening simultaneously — the pattern that forces constant refactoring as the UI evolves and code chases it. Committing a static HTML file first locks in the user flow (what screens exist, what the navigation is, what's out of scope) before Daniel touches the framework. This is also more token-efficient and time-efficient: without this gate, code gets written to a moving target and then deleted or reworked.

The prototype-before-scaffold ordering extends this principle one step further: the prototype shouldn't just shape the build, it should shape the **build plan**. Updating the PRD from the prototype here means `/to-issues` at L4 produces issues that reference real screens, not abstractions. This principle comes directly from dogfooding the build of this platform: L4–L6 happened as a jumble rather than a clean sequence. The learning is that even a rough HTML with placeholder data and fake content is enough to commit to a user flow and avoid downstream rework — and to enrich the PRD before any issue is filed.

**L3 artifact (decided):** A static HTML file committed to the repo — GitHub blob URL (`github.com/user/repo/blob/main/prototype.html`). Static HTML is the right form: no framework knowledge required yet, no dev server needed to review it, and the no-backend constraint forces clarity about what screens exist and how they connect. The `/prototype` skill generates switchable screen variants in a single file — the same pattern as the platform's own `level-screen.html` prototype. The updated PRD lives alongside it in the same repo and flows into L4.

**L3 completion beat:** "Most prototypes live in Figma. Yours lives in your repo — and it's about to shape what you build."

### Level 4 — Scaffold & Build Plan

24. As a user, I want to ask Claude to read my updated PRD.md and scaffold a Next.js project — folder structure, dependencies, local dev server — so that I have a running app without staring at a blank terminal.
25. As a user, I want to iterate the scaffold against the prototype's flow — pushing back when screens or routes are missing — so that the scaffold structurally matches the user flow I committed to at L3.
26. As a user, I want guidance on `.gitignore` and `.env.local` safety before my first push, so that I don't commit secrets to a public repo on day one.
27. As a user, I want to push my scaffold to GitHub (via Claude-native `gh repo create` + push) before running `/to-issues`, so that the repo exists on GitHub for issues to be published to.
28. As a user, I want to run `/to-issues` against my updated PRD to generate GitHub issues — vertical-slice tracer bullets, one per feature — so that my build plan is filed before I write a line of product code.
29. As a user, I want to submit my GitHub issues tab URL to complete Level 4, so that both the scaffold and the build plan are verifiable.

**L4 artifact:** GitHub issues URL (`github.com/user/repo/issues`) — proves the scaffold exists, the repo is on GitHub, and the build plan is filed.

**L4 completion beat:** "The terminal didn't break. You have a running scaffold and a build plan informed by your prototype. That's further than most ever get."

### Level 5 — Tech Design

24. As a user, I want to ask Claude (plain English, no skill) to read my PRD, CONTEXT, prototype, and scaffold and surface the architectural decisions I need to make — so that I'm deciding the data model, auth approach, state management, API shape, and module boundaries explicitly instead of letting them happen by accident.
25. As a user, I want guided prompts that help me produce a TECHNICAL_DESIGN.md using Claude Code, so that I understand my system's architecture before building it.
26. As a user, I want the tech design to introduce system design concepts (frontend, backend, database, AI layer, data flow) in context, so that I learn what I failed in interviews by applying it to my own product.
27. As a user, I want to update my L4 GitHub issues against the new tech design — appending implementation approach to each — so that L6 starts from issues that name both WHAT and HOW.
28. As a user, I want to commit TECHNICAL_DESIGN.md to GitHub to complete Level 5, so that my architecture decision is documented and verifiable.
**L5 chain note:** L5 connects PRD (L2) → Prototype + updated PRD (L3) → Issues (L4) → Tech Design (L5) → Updated Issues. Updating issues at the end of L5 means Claude picks up implementation-ready tickets at L6 instead of re-deriving the approach for each one.

**Living-doc principle (moved to L6-V0):** The chain isn't one-way. L6 build discoveries propagate back up — a code change may require updating the tech design, which may require updating issues, which may require updating the PRD or CONTEXT glossary. Originally planned as L5-V4 (Grace voiceover + slides) but moved to L6-V0 (Soumya face-on-camera with slide cut-ins) because Soumya is the better carrier for cross-bench meta-discipline. Ken reinforces the same message in his voice at L6-V1 (brief reminder) and L6-V4 (when `/diagnose` can't unstick you, check upstream) — repetition is how it lands.

### Level 6 — Build & Test

27. As a user, I want a structured build loop (triage → tdd → build → diagnose → clean → close) instead of jumping between issues, so that I finish a product instead of producing a half-built jumble.
28. As a user, I want `/triage` to pick my next issue, so that I build in the order the tech design requires, not in the order that feels fun.
29. As a user, I want `/tdd` to write a failing test before any implementation, so that I have a verifiable definition of done — and an answer to "what if Claude produces broken code and I can't tell."
30. As a user, I want `/diagnose` to force a systematic debug when I'm stuck, so that I don't burn hours re-prompting Claude in circles.
31. As a user, I want to review the diff with plain Claude after each green test (a cleanup beat, no skill), so that cruft doesn't pile up across the build.
32. As a user, I want to connect Vercel + GitHub early so that every branch deploys to a preview URL — I see my product on the internet while I build, and my L6 artifact is that preview URL.
33. As a user, I want to stay in the driver's seat — no auto mode, ask Claude to explain the code in plain English, ask for an implementation plan per issue, and pressure-test its assumptions — so that I catch wrong paths before they get built.
34. As a user, I want to ask Claude to audit the codebase along one dimension (user states, the state machine, access paths, page structure) and read the report when the build gets tangled, so that I regain a mental model instead of flailing.
35. As a user, I want Claude to hand me the exact Supabase SQL for schema changes, so that database updates during the build don't block me.

**L6 loop note:** The level is a loop, not a sequence. Each open issue goes through triage → tdd → build → diagnose-if-stuck → clean → close. Daniel runs the loop until every issue is closed and every test is green. Vercel is connected early so each branch deploys to a preview URL (preview ≠ production — that's L7). The loop is the antidote to a haphazard build, but the deeper antidote is staying in the driver's seat (L6-V3: no auto mode, explain-in-English, plan per issue, pressure-test assumptions) — lived experience from dogfooding this platform.

### Level 7 — Ship

30. As a user, I want to promote my product to production — with an optional custom domain, my choice — when I decide it's world-ready, so that shipping is a declaration I make, not a technical gate someone imposes.
31. As a user, I want to end-to-end test and bug-bash my live product in a fresh browser, so that I find the things that only break in production before anyone else does.
32. As a user, I want to polish — fix the bug-bash list, redeploy, and re-verify — so that the shipped product is tight, not just live.
33. As a user, I want a conceptual understanding of the ongoing maintenance / continuous-deployment mindset (branch → preview → CI green → production → rollback), so that I know what keeping a product alive looks like — without having to build that discipline now.
34. As a user, I want to submit my live production URL to complete Level 7, so that my shipped product is on record.

### The Final Moment

When Ada receives Daniel's Vercel URL and L7 completes, Soumya's dialogue card reappears — the only time she appears in the UI after onboarding. She opened the Garage door. She closes the loop. One line: *"You said you'd never shipped anything. That was before this week."*

Then: all 7 benches glow amber on the floor plan simultaneously. The Crew gets a notification. The bonus Complete step appears.

The Referral narrative closes here — Daniel is now the person who can send someone else to the Garage.

### Complete (Bonus)

33. As a user, I want to record a 3–5 minute Loom demo of my shipped product to complete the bonus step, so that I have a polished demo artifact ready for hiring managers.
34. As a user, I want my demo to be added to the cohort playlist, so that I can see what other founding members built.
35. As a user, I want the option to join an office hours session with Soumya in a group of 6, so that I can get live feedback on my product and demo.

### The Crew

36. As a user, I want to be invited to The Crew — the founding members' Slack channel — so that I can ask questions and see others progressing.
37. As a user, I want to see when other Crew members complete a station in The Crew, so that social proof pulls me forward when I get stuck.

### Notifications

38. As a user, I want to receive an email when I complete a level, so that each milestone feels acknowledged.
39. As a user, I want the email to tell me what the next level involves, so that I return to the platform knowing what to expect.
40. As a user, I want a reminder email if I haven't progressed in 72 hours, so that the quest doesn't silently stall.

---

## Implementation Decisions

### Module 1: Quest Engine
Owns all progression logic. Tracks level state per user (locked / active / complete), processes completion submissions, and fires unlock events. All progression rules live here — no other module decides what is unlocked.

### Module 2: Completion Verifier
Trust-based. When a user submits an artifact, the platform records it and marks the level complete. No automated checking — the user is paying and their word is sufficient. The artifact is stored for their own record (it becomes part of their GitHub repo output) not for platform validation.

### Module 3a: Auth
Email + magic link. No pre-payment account creation. Daniel pays first; the Stripe webhook creates his account and sends the magic link. On all subsequent visits, Daniel requests a magic link from the auth screen and clicks it to resume his session. No passwords.

### Module 3b: Paywall
Stripe Hosted Checkout. The `/pay` page calls `/api/checkout/create`, which builds a Stripe Checkout Session server-side (`stripe.checkout.sessions.create`) and redirects Daniel to Stripe's hosted payment page. After payment, Stripe redirects Daniel to `/pay/success` (a static page telling him to close the tab and check his email) and fires a `checkout.session.completed` webhook to the platform.

The webhook handler:
1. Extracts `customer_email` from the event
2. Upserts a `users` row (create if new, update if already exists) and sets `paid_at = now()`
3. Seeds seven `quest_progress` rows (L1 active, L2–L7 locked)
4. Calls Supabase admin API (`generateLink`) to mint a magic link for that email
5. Sends the magic link via Resend from Soumya's address — one email, the link to enter the Garage
6. Pushes the customer to Shopify via the Shopify Sync module (Module 8). Sync is fail-quiet — errors are logged but never block the magic-link send

Daniel clicks the link, a Supabase session is created, and he lands on the Onboarding screen.

Email mismatch (Daniel pays with a different email than he later uses) is handled manually by Soumya at founding cohort scale.

### Module 4: Content Layer
A static config (JSON or markdown) mapping each station to: NPC name and portrait, NPC scripted lines (3 states × 3–4 lines), NPC voice file URLs, tutorial video URLs (2–4 per station, optional), written step-by-step instructions (markdown, rendered in mission panel above videos), completion prompt, and expected payload type. Not a database table — content changes are a config deploy, not a data migration.

The `instructions` field carries the functional setup guidance Daniel follows at each station. Tone is direct and practical — the workbench manual, not the NPC voice. The NPC dialogue card carries character; `instructions` carries the steps.

### Module 5: Game UI
A single locked linear path screen. Levels render as nodes: completed (green, checkmark, clickable — re-enters the level in revisit mode), active (highlighted, CTA), locked (greyed out). Each active level shows embedded video + completion prompt. No XP bars, no streaks, no leaderboard at launch. See Technical Design → Navigation & Level Revisit for the revisit rule and nav chrome.

### Module 6: Notifications
Email triggered by Quest Engine unlock events. Three templates: station complete + next station preview, 72-hour inactivity nudge, and Complete bonus step invitation. All emails sent from Soumya directly — one voice, personal. The inactivity nudge in particular: a short note from Soumya, not a platform notification. 3–4 lines max.

### Module 7: Marketing Surfaces

Two surfaces, each with a distinct job. They do not compete — they convert different traffic at different moments in the funnel. Both feed the same backend (Module 8 keeps Shopify as the Customer SoT regardless of surface).

**Surface 1 — Shopify Storefront** (`productmanagerproblems.com`).
The sales landing for PMP services and products, including the quest. Multi-product: this is where other PMP offerings live alongside the quest. Captures leads via Shopify forms — emails land directly in Shopify as `lead`-tagged customers. The CTA for the quest points to the quest app's `/pay` route, which initiates Stripe Hosted Checkout. Soumya owns and edits this in Shopify's CMS; the copy is not version-controlled in this repo.

**Surface 2 — Game Landing** (Garage Exterior + Game Intro scenes, in this Vercel app).
Purpose-built conversion surface for the quest specifically. Cinematic and immersive — the CRT/Garage world begins here. Two scenes:
- **Exterior** — Garage doors, Soumya at the door, "Enter" CTA → Game Intro
- **Game Intro** — Sells the concept via text + video, "Pay Once to Enter" CTA → Stripe Checkout

Audience differs: the Shopify storefront converts cold traffic from search, social, and email lists; the Game Landing converts traffic that's already curious about the quest specifically (direct link, retargeting, referral from the storefront).

See "Visual Design & Scene Architecture" and the Scene Flow table for the scene-by-scene spec of the Game Landing.

**Backend integration**: Both surfaces converge into Stripe Checkout for payment. The Stripe webhook syncs the resulting customer to Shopify (Module 8) — regardless of which surface they entered through, the Marketing Record lives in Shopify as the customer source of truth.

---

The remainder of this module captures the **sales copy reference** for Surface 1 (Shopify Storefront). Not a spec for Vercel — Soumya updates the live copy in Shopify. Retained here as the canonical messaging frame so storefront edits stay aligned with positioning decisions made elsewhere in this PRD.

**Visual treatment**: Dark palette with Garage imagery as atmosphere. Not the full CRT amber phosphor treatment — that aesthetic is reserved for the in-quest experience. The storefront is the storefront; the CRT world begins after payment.

**Primary conversion hook**: Learn by building. The page is built around one claim: you become a builder by building, not by watching someone build. Market opportunity (AI-native roles exploding) is the urgency layer. Identity shift is the emotional payoff — not the hook.

**Section order:**

1. **Hero** — Headline: *"You learn to build by building."* Subheadline: *"7 stations. A live product. A GitHub repo. The work you've been avoiding — done, with structure."* CTA: *"Join the Founding Crew — $79"*

2. **The Moment** — Structural market shift, not company-specific news. Key stats: AI-native PM roles growing +89.7% YoY, 71% of hiring managers pick AI skills over experience, AI PM median comp $198K. One current named anchor for immediacy. Compensation table carried over from existing productmanagerproblems.com page.

3. **The Problem** — Second person, hyper-specific. The exact scenario: another course taken, another framework memorized, still can't ship a thing. Closes with: *"You don't become a builder by watching someone build. You become a builder by building."*

4. **The Artifact** — Three concrete items with no adjectives: `github.com/yourname/your-product` (real repo with commit history), `yourproduct.vercel.app` (live deployed URL), Loom demo URL. One line underneath: *"Not a certificate. Not a completion badge. The work itself."*

5. **The Methodology** — Dogfooding + anti-Lovable callout. No founder name used. Copy: *"The Garage was built using the exact stack and process you'll use in the quest. Claude Code, Vercel, Supabase, GitHub. Not Lovable. Not Replit. Not v0. The repo is real. The URL is live. The method works because it's what works inside companies."* Links to the quest's own GitHub repo and live Vercel URL. Garage owner portrait (see Visual Assets below) appears here as a character, not a named individual.

6. **The Quest** — Fear arc format. One before/after line per level. Not a curriculum list. Example: *"Never used a terminal → your repo is live. Failed system design → you wrote the architecture doc."* All 7 levels shown.

7. **The World** — Garage Exterior image (see Visual Assets). One line copy: *"This is the Garage. Seven stations. You walk in as a PM. You walk out as someone who ships."* NPC teaser: *"Seven stations. Seven key holders. Dot opens the door."*

8. **The Crew** — Founding cohort framing. Copy: *"Founding Crew pricing: $79 until June 30. $149 from July 1. No exceptions."* Placeholder section for founding member testimonials — populated after the first cohort ships. The $399 tier (post-hire testimonial) is NOT shown at launch.

9. **CTA repeat** — Same button as hero: *"Join the Founding Crew — $79"*

**Pricing:**
- $79 founding cohort price, deadline: June 30, 2026
- $149 from July 1, 2026
- $399 tier (after first hire testimonial) held back until triggered

**Visual Assets for Landing Page:**

| Asset | Source | Section |
|---|---|---|
| Garage Exterior — Soumya at door (16:9) | Midjourney inventory #1 | The World |
| Station Map interior (16:9, cropped) | Midjourney inventory #2 | The Quest |
| Garage owner portrait (2:3) | **New Midjourney image needed** | The Methodology |
| Quest GitHub repo screenshot | Real screenshot | The Artifact |
| Quest Vercel URL screenshot | Real screenshot | The Artifact |

**New Midjourney prompt for Garage owner portrait:** 80s underground hacker garage, neon cyan and magenta rim lighting, green phosphor screen glow, woman standing near the garage entrance (not at a workbench — that's NPC framing), full Garage visible behind her, `--ar 2:3 --style raw --v 6.1`. Consistent with NPC bust art direction. No name or personal attribution appears on the landing page — she is the Garage owner character.

### Module 8: Shopify Sync

Shopify is Soumya's marketing source of truth. Sign-up leads collected on her Shopify storefront and paying customers from this app must live in one place so segmentation, email campaigns, and BI run off a unified customer list.

**What Shopify owns**: marketing records (leads + paying customers, tags + metafields for segmentation).
**What Shopify does NOT own**: payments (Stripe stays canonical), quest identity (Supabase stays canonical), quest state.

**Trigger**: only `checkout.session.completed` from the Stripe webhook. Quest milestones (level complete, quest complete) do **not** push to Shopify in v1 — see Out of Scope.

**Upsert pattern**: REST search-by-email → PUT (patch metafields) if a customer already exists for that email (most often the lead-converted case), POST (create with metafields inline) if not. No native Shopify "upsert by email" API exists.

**Identity field**: the returned Shopify `customer.id` is stored on `users.shopify_customer_id` so subsequent operations skip the search.

**Push payload — native fields**:
- `email`
- `accepts_marketing: true` (implicit consent — paying = opted in; covered by ToS surface in account settings, see Out of Scope)

Name is **not** collected at checkout. Stripe Checkout stays minimal to maximize conversion. Name and other enrichment data come later via a separate post-payment enrichment campaign (Out of Scope).

**Push payload — customer metafields** (namespace `product_builder_quest`):

| Key | Type | Source |
|---|---|---|
| `is_paid` | boolean | `true` |
| `is_founding_cohort` | boolean | `true` (until cohort ramp) |
| `quest_version` | single_line_text | `"v1"` |
| `tier_amount` | integer (cents) | Stripe session `amount_total` |
| `paid_at` | date_time | Stripe event `created` |
| `stripe_session_id` | single_line_text | Stripe session `id` (audit trail) |

Metafields are used instead of tags so analytics aggregations (AVG `tier_amount` per cohort, time-series of `paid_at`, BI exports) stay typed. Each metafield definition must be created in Shopify admin (Settings → Custom data → Customers) before the integration ships — otherwise values are stored as unstructured and don't appear in segment builders or typed exports.

**Auth**: custom Shopify app installed in Soumya's store admin. Admin API access token in Vercel env (`SHOPIFY_ADMIN_API_TOKEN`); store domain in `SHOPIFY_STORE_DOMAIN`. Scopes: `read_customers`, `write_customers`. No OAuth handshake — one store, one token.

**Failure mode**: synchronous, fail-quiet. The Shopify upsert runs inside the Stripe webhook handler wrapped in try/catch. Errors log loudly but never block magic-link delivery. Companion reconciliation script (`scripts/sync-shopify-backlog.ts` or equivalent) reads Stripe `checkout.session.completed` events for a date window and re-runs the push for any customer missing from Shopify. Run manually after a known Shopify outage; schedulable as cron later if cadence justifies it.

**Email-mismatch policy (lead → paying)**: accept the dupe. If a lead signed up with one email and pays with another, Shopify gets two customer records. We do not try to detect or merge across the boundary — there's no shared identifier and fuzzy matching is unreliable. Soumya runs Shopify's admin dup-detection view quarterly and merges via the `customerMerge` API when worthwhile.

**Refund and chargeback policy**: deferred. Stripe `charge.refunded` and `charge.dispute.created` are not yet handled. Soumya needs to define the refund product experience first. Until then, refunds happen manually in Stripe and Shopify is not updated — the "paying customers" segment will include refunded customers until policy ships. Tracked in Out of Scope.

### API Routes

Two custom server-side endpoints. Everything else (auth, session, reading quest state) is handled by Supabase directly from the client.

- `POST /api/webhooks/stripe` — receives `checkout.session.completed` event; upserts `users` row with `paid_at`; seeds `quest_progress`; generates magic link via Supabase admin API; sends it via Resend; pushes customer to Shopify via Module 8
- `POST /api/quest/submit` — receives `{ levelId, artifact }`, marks level complete, unlocks next level, triggers Resend notification email

### Stack
- **Framework**: Next.js (web-first)
- **Database**: Supabase (user records, quest state, payment status)
- **Deployment**: Vercel
- **Payments**: Stripe Hosted Checkout (server-side `checkout.sessions.create`) + webhook
- **Email**: Resend (simple API, good DX)
- **Marketing CRM**: Shopify (custom app installed in store; customer records + metafields drive segmentation and campaigns — see Module 8)
- **Video hosting**: Vimeo Pro — domain-locked embeds so videos only play inside the platform. URLs stored as plain strings in the Content Layer config.

### Data Model

Two Supabase tables:

```
users
  id                    uuid         PK
  email                 text         unique
  paid_at               timestamptz  nullable
  onboarded_at          timestamptz  nullable     — set on Onboarding Enter click
  shopify_customer_id   text         nullable     — Shopify customer GID, set by Module 8
  created_at            timestamptz

quest_progress
  id            uuid  PK
  user_id       uuid  FK → users.id
  level_id      int   (1–7)
  status        text  (locked | active | complete)
  artifact      text  nullable
  completed_at  timestamptz  nullable
```

`artifact` stores whatever the user submitted for that level: GitHub username (L1), repo URL (L2–L5), preview URL (L6), production URL (L7). One row per user per level, seeded on quest unlock. (Bonus/L8 stores a Loom URL separately — see below.)

`shopify_customer_id` stores the Shopify customer GID returned by the Module 8 upsert call. Null until the first successful sync. Lets future operations (refund handling, post-payment enrichment) patch by ID instead of re-searching by email.

---

## Technical Design

> This section documents what has been decided. Items marked **[ENGINEER REVIEW]** are proposed but need a technical reviewer to confirm approach, flag issues, or suggest alternatives before build starts.

### Architecture Overview

A Next.js web app deployed on Vercel. Supabase handles auth, database, and session management. Two custom API routes handle the only server-side operations that Supabase can't own: receiving the Stripe payment webhook and processing level submissions. Everything else — reading quest state, auth session checks — happens client-side via the Supabase SDK.

```
Browser
  └── Next.js (Vercel)
        ├── /app/*              — page routes (auth-gated)
        ├── /api/webhooks/stripe — Stripe webhook handler
        └── /api/quest/submit   — level submission handler
              └── Supabase       — users + quest_progress tables
              └── Resend         — notification emails
```

### Data Model

Two Supabase tables:

```
users
  id                    uuid         PK  (Supabase auth user id)
  email                 text         unique
  paid_at               timestamptz  nullable
  onboarded_at          timestamptz  nullable    — set on Onboarding Enter click; scene-visibility flag
  shopify_customer_id   text         nullable    — Shopify customer GID, set by Module 8
  created_at            timestamptz

quest_progress
  id            uuid         PK
  user_id       uuid         FK → users.id
  level_id      int          1–7
  status        text         locked | active | complete
  artifact      text         nullable
  completed_at  timestamptz  nullable

bonus_submissions
  (one row per user — the Level 8 artifact, a Loom URL)
```

`artifact` stores whatever the user submitted: GitHub username (L1), repo URL (L2–L5), preview URL (L6), production URL (L7). Seven `quest_progress` rows are seeded for a user when their quest unlocks (all locked, except L1 which becomes active).

Level 8 (Bonus) is conceptually part of the quest axis but stored in `bonus_submissions`, not `quest_progress` — it is optional, gates nothing, and sits outside the L7 completion boundary.

`shopify_customer_id` is set by the Shopify Sync (Module 8) on first successful push. Stored as the Shopify GID string (`gid://shopify/Customer/{id}`). Null until first sync; remains null if the sync has failed and not yet been reconciled.

**[ENGINEER REVIEW]** Should `users` extend the Supabase `auth.users` table via a trigger, or be a standalone table joined by email? Using Supabase auth's built-in user ID as the PK is the cleaner path but needs confirmation.

### User State Model

A user is described by **two axes plus one flag** (see CONTEXT.md → User State Model):

- **paid** (axis): `users.paid_at` set or not
- **quest** (axis): position in L1–L8 (L8 = Bonus, optional, outside the completion boundary)
- **onboarded** (flag): has the Onboarding scene been dismissed via its Enter click — a scene-visibility gate, not a state axis

**Session is plumbing, not state.** It answers "do we recognize which human this browser belongs to?" Surfaces reason about *known paid user* vs. *unknown visitor* — never about "has a session".

### Access Routing

The middleware is the **single owner** of all access routing. Pages assume the right audience and just render — no page-level `redirect()` duplicates.

| Who | Path | Middleware action |
|---|---|---|
| Known paid user | `/`, `/game-intro`, `/pay`, `/pay/success`, `/auth` (any pre-payment or auth surface) | → `/quest`. No per-page exceptions. Kills the double-checkout path at `/pay`. |
| Known paid user | `/quest`, `/account` | Render. |
| Known unpaid user | protected path | → `/pay` |
| Unknown visitor | protected path | → `/auth` |
| Unknown visitor | `/`, `/game-intro`, `/auth`, `/pay`, `/pay/success` | Render — all public. |

`/pay` is public: its job is "if you haven't paid, start Stripe Checkout" — anonymous or signed-in-unpaid alike.

**Self-heal invariant**: a paid user always has quest state. If `/quest` finds a paid user with zero `quest_progress` rows (webhook crashed mid-seed), it re-seeds L1-active on the spot and renders — never redirects. Same idempotent seeding code as the webhook.

**Ops invariant**: never delete a `public.users` row without deleting the matching `auth.users` row — an orphaned session reads as unpaid. Not handled in code; restore-the-row support case.

### Auth Flow

Magic link, no passwords, no OAuth. Sign-in is for paying customers only.

1. **Discoverability**: Exterior and Game Intro each carry a quiet "Sign in" link → `/auth`. Buy is the loud path; sign-in is the quiet one.
2. User enters email at `/auth`. The server checks `paid_at` **before** sending — unpaid emails get nothing (and no Supabase user record is created). Static copy on the screen explains: sign-in is for players who've already paid, with a sign-up link to `/game-intro`. The per-email response stays neutral ("if that email has access, a link is on its way") so the form can't be used to probe which emails have paid.
3. The magic link lands on the `/auth/callback` interstitial (defeats email-scanner pre-click); the user clicks through, `verifyOtp` creates the session, and they land at `/quest`.
4. The `next` redirect param is validated against an allowlist of known relative paths — never a raw redirect (closes the open-redirect surface found in the access-paths audit).

**Failure handling — don't distinguish, recover.** Expired, consumed, superseded, and garbage links all land on one error state: *"That link has expired or was already used. No problem — enter your email and we'll send a fresh one."* with the email form directly beneath, plus a static teaching line: *"Requesting a new link cancels any older ones."*

### Navigation & Level Revisit

See ADR 0003 (scene-state navigation, not URL-addressable levels).

- **Nav chrome**: every authenticated screen carries a minimal persistent header — "GARAGE MAP" (left, → Station Map; inert on the map) and "ACCOUNT" (right, → `/account`). No progress indicator. Logout lives in Account.
- **Station Map always renders at `/quest`** — "all 7 complete" is a map state (glowing benches + Bonus card), not a separate page. Removes the 100%-short-circuit that made the Bonus screen unreachable.
- **Completed benches are clickable.** Revisiting a completed level shows the full workbench — NPC dialogue, steps, all tutorial videos — with the submission form replaced by a completion card (completed status + submitted artifact). The level never loses content; it only swaps the form for the receipt.
- **Onboarding replay**: a welcome card at the top of the Station Map re-opens the Onboarding scene any time. The `onboarded_at` flag (set on the Enter click, never on view) only decides whether `/quest` opens on Onboarding or the map.

### Payment Flow

1. User clicks the quest CTA (from Shopify landing or in-app Game Intro), lands on `/pay`
2. `/pay` calls `/api/checkout/create` → server creates a Stripe Checkout Session and returns the redirect URL
3. User completes payment on Stripe's hosted page — Stripe fires `checkout.session.completed` to `/api/webhooks/stripe`
3. Webhook handler extracts `customer_email`, finds matching row in `users`, sets `paid_at = now()`
4. Webhook handler pushes the customer to Shopify (Module 8) — upsert by email, write metafields, store returned `customer.id` on `users.shopify_customer_id`. Fail-quiet: errors log but do not block.
5. On next page load, the quest unlocks: L1 set to active, L2–L7 seeded as locked

Email mismatch (user registered with one email, paid with another) handled manually by Soumya at founding cohort scale. Across the Shopify lead/payment boundary, the same mismatch produces a duplicate Shopify customer record — accepted, cleaned up quarterly via `customerMerge`.

**[ENGINEER REVIEW]** Stripe webhook signature verification must be implemented to prevent spoofed webhook calls. Use `stripe.webhooks.constructEvent()` with the endpoint secret.

### Quest Engine

Lives inside `/api/quest/submit`. On receiving `{ levelId, artifact }` from an authenticated request:

1. Confirm the requesting user owns a `quest_progress` row for `levelId` with `status = active`. If not, reject.
2. Update that row: `status = complete`, `artifact = artifact`, `completed_at = now()`
3. If `levelId < 7`: update the L`levelId + 1` row to `status = active`
4. Trigger Resend email (level complete + next level preview)

Submitting a locked level is rejected. Submitting an already-complete level is idempotent — returns success, changes nothing.

No automated artifact verification. The user's submission is trusted.

### Content Layer

A single TypeScript file (`/content/levels.ts`) exporting a `LEVELS` array. Not a database table — content changes are a code deploy, not a data migration.

Proposed shape per level — **[ENGINEER REVIEW]** confirm this covers everything the UI components need:

```ts
{
  id: number                  // 1–7
  name: string                // 'Environment'
  npc: {
    name: string              // 'Dot'
    portrait: string          // '/npcs/dot.jpg' — path to image asset
    lines: {
      waiting:   string       // shown before user submits
      reviewing: string       // shown after submit, before complete
      unlocking: string       // the completion beat line
    }
    voice: {
      waiting:   string       // Vimeo URL
      reviewing: string       // Vimeo URL
      unlocking: string       // Vimeo URL
    }
  }
  tutorials: string[]         // Vimeo URLs, 2–4 per level, optional
  completionPrompt: string    // 'Submit your GitHub username'
  artifactLabel: string       // label shown on the input field
  artifactPlaceholder: string // 'e.g. daniel-hayes'
}
```

### Notifications

Triggered by the Quest Engine after each level completion. Sent via Resend from Soumya's email address (`soumya@productmanagerproblems.com`).

Two templates at launch:
- **Level complete** — confirms the level, previews what comes next. Sent on every L1–L7 completion.
- **Quest complete** — fires when L7 completes. Includes Crew (Slack) invite link and office hours booking link.

The 72-hour inactivity nudge is out of scope for launch — handled manually.

**[ENGINEER REVIEW]** Confirm Resend template approach: hardcoded HTML in the route handler vs Resend's template feature vs React Email components.

### Asset Hosting

NPC portraits (8 images: 7 NPCs + Soumya) and NPC voice clips (~30 short audio files) need a home.

**[ENGINEER REVIEW]** Options: static assets in `/public` (simple, in the repo, served by Vercel CDN), Supabase Storage (separate from code), or a third-party CDN. For founding cohort scale, `/public` is likely sufficient. Confirm max asset size constraints on Vercel's free/pro tier.

---

## Testing Decisions

A good test verifies observable behavior from the outside — what the module returns or emits — not how it does it internally. Tests should not break when implementation details change.

### Quest Engine — test this module
- Level unlocks only after the previous level is verified complete
- Submitting completion for a locked level is rejected
- Submitting completion for an already-complete level is idempotent
- Unlock event is emitted exactly once per level completion

### All other modules — no automated tests at launch
Auth, Paywall, Game UI, Content Layer, and Notifications are verified manually during the founding member cohort.

---

## Out of Scope

- XP bars, streaks, badges, or leaderboard
- Study group matchmaking built into the platform (manual Slack for launch)
- Automated demo day infrastructure (async Loom submission, manual playlist curation)
- Embedded Stripe Elements / inline checkout (Stripe Hosted Checkout is the launch path)
- Mobile-native UX redesign (desktop is the designed experience; all screens must be mobile-responsive — layout reflows correctly, nothing broken — but mobile is not the primary design target)
- Support for multiple quest paths or curated product menus (one quest for founding member cohort)
- Admin dashboard for Soumya to monitor cohort progress
- Automated 72-hour inactivity nudge (handled manually for founding cohort)

### Shopify Sync (Module 8) — explicitly parked

- **Scope B (quest-milestone pushes)** — `level_complete`, `quest_complete` and similar events do not flow to Shopify in v1. Build when retention motion is proven and segmentation by milestone is the bottleneck.
- **Refund and chargeback handling** — Stripe `charge.refunded` and `charge.dispute.created` events are not wired. Refund experience needs to be defined first (lenient vs strict access revocation; chargeback fraud posture).
- **Post-payment enrichment campaign** — collecting name, role, LinkedIn, and other Daniel-attributes after payment and writing them back to Shopify metafields. The mechanism (Shopify form vs Klaviyo form vs in-product survey) is undecided.
- **ToS surface in account settings** — page that covers the implicit marketing-consent stance. Needed before mailing campaigns; not yet built.
- **Lead → payment email continuity** — passing the Shopify-landing email through to Stripe Checkout to reduce duplicate Shopify customer records. Real plumbing across Shopify → Vercel boundary; not justified until dup volume becomes a problem.
- **Name collection at Stripe Checkout** — deliberately skipped to keep checkout frictionless; revisited if marketing emails require name personalization sooner than the enrichment campaign ships.
- **Stripe webhook event-id idempotency** — pre-existing: a Stripe retry would re-send the magic-link email. Not introduced by Shopify Sync; orthogonal. File as separate hardening ticket.

- B2B / team purchasing flow

---

## Further Notes

- **Total quest duration**: 8–10 hours, self-paced. Level 1 ~30 min; Level 6 ~2–3 hours.
- **Founding member pricing**: $79, date-limited promotion. Raises to $149 after deadline, $399 after first hire testimonial.
- **Users bring their own tooling**: Claude Code, GitHub, Vercel, Supabase accounts are user-supplied prerequisites. The platform does not provide API access.
- **Dogfooding**: This platform is built using the same stack and process the quest teaches. The product-builder-quest GitHub repo is the working artifact.
- **Demo day**: Async Loom submission. Optional live office hours in groups of 6 with Soumya post-completion.
- **The target user**: Daniel — 10+ years PM, recently laid off, needs something he can point to in an interview. He does not have a learning problem. He has a credential and performance problem.
