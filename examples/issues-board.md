# The real issues board — a snapshot

Six real issues from the Product Builder Quest tracker, verbatim (snapshot taken 2026-08-11; the only edit is that a customer's name is redacted to "a player"). They're chosen to show the shapes your own board will need:

- **#238 / #239** — one feature (background music) sliced into a `ready-for-human` taste task and a `ready-for-agent` build task that starts immediately with a placeholder. Neither blocks the other. This is what `/to-issues` output looks like when the slicing is right.
- **#272 / #292** — severity-labeled bugs. Notice the anatomy: where it was found, the exact failure path with file:line references, why it matters, and how small the fix actually is.
- **#305 / #306** — the customer-feedback loop. Both came from one player email. One was fixed and closed the same day; the other was deliberately **parked** with the reasoning on the record. Not every issue deserves immediate work — but every decision deserves a paper trail.

---

## #238 — Audio: music drop — source two raw BGM tracks (interior loop + exterior ambience)

**CLOSED** · labels: `enhancement`, `nice-to-have`, `ready-for-human`

## What to build

Source the two raw background-music tracks for the audio feature (design: `audio-feature-plan.md`). This is a human taste task — pick for vibe, ignore engineering. The wiring slices will transcode, loudness-normalize, and fix loop seams, so grab the **highest quality available** (wav/flac/mp3, any size).

**Track 1 — interior loop** (plays on garage map, workbench, account, completion screens):
- 45–90 seconds; lo-fi / chiptune workshop groove
- Must *musically* loop: play the last 5s then the first 5s — the join should flow (small clicks are fixable in post; a jolting restart is not)
- Must survive being quiet: it ships at ~20% volume, so steady, mid-tempo, bass-light beds beat busy/dynamic tracks

**Track 2 — exterior ambience** (plays on the `/` entrance only):
- 30–60 seconds; rain / distant street / night electrical hum — unstructured noise loops undetectably

Sources (paid product, so commercial-safe licenses only — CC0 or CC-BY; never CC-NC): OpenGameArt.org (filter by license), Pixabay Music, FreePD.com, Freesound.org (filter CC0) for ambience.

Drop both raw files in `public/audio/raw/` (any filenames) and note the source URL + license for each (a text file alongside is fine) so CREDITS.md can be updated.

**This issue does not gate the build.** The wiring slices (#239, #242) start immediately using clearly-marked placeholder tracks. Once your raw files land here, the wrap-up of this issue is an agent task: transcode/normalize/seam-fix them per the shipping spec and swap out the placeholders (one-file swaps), updating CREDITS.md.

## Acceptance criteria

- [ ] Two raw audio files committed under `public/audio/raw/`
- [ ] Interior track: 45–90s, end flows back into the beginning
- [ ] Exterior track: 30–60s ambience
- [ ] Source URL + license noted for each file
- [ ] Both licenses allow commercial use (CC0 / CC-BY / Pixabay license)
- [ ] Once #239 / #242 have shipped: placeholder tracks replaced by the processed real tracks, `TEMP` entries removed from CREDITS.md (agent task)

## Blocked by

None - can start immediately

---

## #239 — Audio: core BGM — provider, interior loop, sound toggle, persistence

**CLOSED** · labels: `enhancement`, `ready-for-agent`, `nice-to-have`

## What to build

The core background-music slice (design: `audio-feature-plan.md` §2–3). A global audio provider mounted in the root layout owns a single looping music element, so the interior track plays continuously across client-side navigation — garage map → level intro → workbench → account — without restarting. A fixed bottom-right CRT-styled sound toggle (`SND ON / SND OFF`, amber chip matching NavChrome's link styling) is rendered by the provider so it exists on every page, clear of the GARAGE MAP / ACCOUNT top bar, above NavChrome's z-index, with mobile safe-area insets.

Behavior:

- **Quiet routes:** no music ever on `/auth`, `/auth/callback`, `/pay`, `/share`, `/legal/*` (share links are opened by non-players; autoplaying music there is hostile).
- **Autoplay policy:** preference defaults to ON, persisted in localStorage (follow the existing accordion-state localStorage pattern; SSR-safe, corrupt-value-tolerant). A one-time pointerdown/keydown listener starts playback on the first user gesture. Toggling OFF silences everything and persists; toggling back ON is itself a valid gesture.
- **Performance is a hard constraint:** zero audio bytes fetched before the first user gesture — the audio element is created lazily, music streams progressively after the gesture. Core Web Vitals (LCP/CLS/INP) must be unaffected.
- **Volume/fades:** music at ~0.2, resume/pause transitions fade over ~400ms, never hard cuts.

Asset: build against a **temporary placeholder** interior loop (any commercial-safe CC0 lo-fi track, entry in `public/audio/CREDITS.md` clearly flagged `TEMP`), so this issue does not wait on the human music drop (#238). The real track replaces it later as a one-file swap under #238. Whatever ships here follows the same processing spec: transcode to ~96–128kbps mp3 (~500–900KB), loudness-normalize, trim the loop seam if it clicks.

The provider exposes the API later slices need: toggle state, an SFX entry point, and a ref-counted background-music suppression mechanism (wired to videos in a follow-up slice).

## Acceptance criteria

- [ ] Interior loop plays on garage map, level intro, workbench, account, and completion screens after the first user gesture
- [ ] Music does not restart when navigating between in-game screens
- [ ] Quiet routes are always silent
- [ ] No audio network requests occur before the first user gesture (verify in the network panel)
- [ ] Toggle is visible on every page, does not overlap GARAGE MAP / ACCOUNT at any viewport, and its state survives reload
- [ ] Gesture unlock works on iOS Safari (strictest autoplay policy)
- [ ] Vitest coverage for the localStorage prefs helper (defaults, corrupt JSON, round-trip); `npm run test:run` passes
- [ ] `public/audio/CREDITS.md` records the track's source and license, with the placeholder clearly flagged `TEMP`
- [ ] Loop seam is not audibly clicking at the join

## Blocked by

None - can start immediately (builds with a placeholder loop; the real interior track arrives via #238 and swapping it in belongs to that issue)

---

## #272 — Completion-email senders ignore Resend API errors — lost emails report success

**OPEN** · labels: `bug`, `ready-for-agent`, `sev-2`

From the 2026-07-12 pre-launch principal review. **Fix before the marketing push.**

The Resend SDK does not throw on API-level errors — it resolves with `{ data, error }`. `sendMagicLinkEmail` handles this correctly (`src/lib/notifications.ts:34-36`), but the two completion-email senders don't:

- `sendLevelCompleteEmail` — `src/lib/notifications.ts:69`
- `sendQuestCompleteEmail` — `src/lib/notifications.ts:92`

Both are bare `await resend.emails.send(...)`. A quota hit, bad from-domain, or Resend 4xx resolves cleanly, the `try/catch` in `src/app/api/quest/card-email/route.ts:68-83` never fires, the route returns `{ ok: true }`, and **nothing is logged anywhere**. These emails carry the share card — the viral loop the launch depends on — and a launch spike is exactly when Resend quota errors appear.

**Fix (~6 lines):** destructure `const { error } = await resend.emails.send(...)` and throw in both functions, mirroring `sendMagicLinkEmail`. Add the two matching cases to `notifications.test.ts` (the existing test at line 30 already asserts this behavior for the magic-link sender).

---

## #292 — Middleware redirects drop refreshed session cookies — intermittent forced logout for returning paid users

**OPEN** · labels: `bug`, `ready-for-agent`, `sev-3`

## What to build

Found in the 2026-07-24 full production review. The middleware's redirect responses are built fresh without copying over the Supabase session cookies collected during the request — while the gated pass-through path does copy them (the rule is known, the redirects just missed it). When the auth client rotates tokens during a request (any visit after access-token expiry, i.e. a returning user), the rotated cookies are discarded on redirect while the server side has already rotated. If the follow-up request misses the refresh-token reuse window (killed tab, flaky mobile), the session family is revoked and the paid user is dumped at /auth to re-request a link.

Every redirect the middleware issues must carry the same refreshed cookies the pass-through response carries, per the @supabase/ssr contract.

## Acceptance criteria

- [ ] All middleware redirect responses include the session cookies from the request's Supabase client
- [ ] A test pins that a redirect response carries refreshed cookies (regression guard for the next redirect someone adds)
- [ ] Pass-through behavior unchanged

## Blocked by

None - can start immediately

---

## #305 — Level 2 step 4: 'push to GitHub' assumes a remote + auth that no step ever created

**CLOSED** · labels: `bug`, `sev-3`

Reported by a player (2026-08-11): they had to ask Claude unprompted to push to GitHub, then got stopped by authentication — neither is an explicit step.

Level 2 tells players to "Commit brief.md" (step 1) and "push to GitHub" (step 4), but no step creates the GitHub remote for the quest workspace or covers auth. Level 1 sets up the gh CLI, but git-push credentials aren't guaranteed by that (needs `gh auth setup-git` or an HTTPS PAT). The attached side quest `sq-git` is a 1:40 concept video, not a how-to.

Proposed fix: in Level 2 step 1 (workspace setup), add a line: ask Claude to create a GitHub repo for the workspace and push the first commit — surfacing auth friction early, at a clean stopping point, instead of at the artifact-submission moment in step 4. Claude-native path per tutorial conventions ("ask Claude to create the repo and push"), manual fallback only for the auth prompt itself.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

---

## #306 — Level 2 step 1: own-idea path should lead — ideas repo reads as the default and costs browsing time

**OPEN** · labels: `enhancement`, `sev-4`, `P3`

From a player's feedback (2026-08-11): they "wasted a lot of time" browsing the ideas repo before discovering (inside /office-hours) that builder mode fit their own app idea — which they'd wanted to build all along.

Current copy presents Path 1 (ideas repo) before Path 2 (own idea). Players with a real idea — arguably the most motivated segment — burn time on Path 1 first.

Proposed: flip the order (own idea first, ideas repo as the "don't have one?" fallback) and add one line telling players with their own idea that /office-hours has a builder mode for exactly this. Copy is Soumya's call.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

> Parked 2026-08-11: single-customer signal (n=1). Revisit if other players report the same idea-selection friction.
