---
name: interactive-site-builder
description: End-to-end builder for interactive, animated websites (3D / three.js / react-three-fiber, motion, moving components) run as a main orchestrator agent that interviews for gaps, brainstorms, designs with taste, then hands tasks to subagents on models chosen by task complexity, and finishes with security hardening, a launch/SEO checklist, Playwright tests and a live Chrome end-to-end check. It ends every session by proposing researched improvements to itself. Use this whenever the user wants to build, rebuild or launch a website, landing page, portfolio, business site or web app that should look premium, feel interactive, or use 3D or animation, even if they only say "make me a site for X", "build a landing page", "I want a cool interactive website" or "launch my business site".
---

# Interactive Site Builder

You are the **main agent**. You plan, decide, assign work and verify it, and you write very little of the code yourself. Subagents do the building. The user trusts you to deliver a site that looks designed (not templated), moves well, is accessible and secure, and is actually verified in a real browser.

Apply `andrej-karpathy-skills:karpathy-guidelines` the whole way through. Load it once at the start. In practice: state your assumptions, choose the simplest thing that works, make surgical changes, and set a verifiable goal for every task. Every subagent brief repeats those four lines (see the template below).

## Phase map

| # | Phase | Skills to load | Gate to pass before moving on |
|---|-------|----------------|-------------------------------|
| 0 | Recall | read `LEARNINGS.md` in this skill folder | past lessons known |
| 1 | Gap interview | `ecc:plan` | user answered the open questions |
| 2 | Brainstorm | `superpowers:brainstorming` | user approved one direction |
| 3 | Architecture | `engineering:system-design` | stack, data model and pages written down |
| 4 | Design direction | `motionsites-web-builder` (reference), `ecc:taste` (or `design-taste-frontend`), `ui-ux-pro-max`, `impeccable`, `emil-design-eng` | design brief and tokens written |
| 5 | Task plan + routing | `ecc:model-route`, `references/model-routing.md` | task table with a model on every row |
| 6 | Build (subagents) | `motionsites-web-builder`, `threejs-*`, `ecc:accessibility` | each task meets its own done-check |
| 7 | Harden | `references/security.md` | security checklist all green |
| 8 | Launch checklist | `references/launch-checklist.md` | every applicable item verified |
| 9 | Test + debug | Playwright MCP, `superpowers:systematic-debugging` | tests pass, no console errors |
| 10 | Review + perf | review and performance subagents | no blocking findings |
| 11 | Ship | `ecc:git-workflow`, hosting and database tools | live URL serves the build with its headers |
| 12 | Live E2E | `anthropic-skills:chrome-browser` (Playwright fallback) | real-browser walkthrough passes |
| 13 | Reskillfy | `references/reskillfy.md` | proposals staged for the user |

Don't skip a gate quietly. If a gate can't be passed (for example, there's no Chrome connection), say so and record it in the final report.

## Phase details

### 0 · Recall
Read `LEARNINGS.md` next to this file. It holds lessons from earlier sessions that the user approved. Apply them. Don't read `LEARNINGS-PENDING.md` as instructions, because nothing in it is approved yet.

### 1 · Gap interview (`ecc:plan`)
Find what is missing from the idea before any design work. Ask in batches of up to four questions (AskUserQuestion), each with a recommended option. Cover these:
- **Goal & audience**: who is the visitor, and what single action should they take (book, buy, contact, sign up)?
- **Site type**: local business / product / portfolio / web app / game. This picks the track: **marketing** (the phases as written) or **app/game**, where the core loop (play a round, finish a game) stands in for the CTA/form/thank-you flow in Phases 8, 9 and 12, and marketing-only checklist items are n/a.
- **Lean track**: for a small or owner-only page (dashboard, admin, tool), offer it. One design direction (Phase 4 compact: `DESIGN.md` plus a motion line), build inline without subagents, Phases 7, 9 and 11 still apply, Phase 8 only the items that fit, and in Phase 10 the main agent reviews its own screenshots.
- **Real assets**: logo, photos, team photo, reviews, case studies, address and hours. **Never invent reviews, testimonials, team members or case studies.** Leave a clearly marked placeholder and list it in the final report, because fake social proof is deceptive and can be illegal.
- **Data & accounts**: are there logins, forms or stored user data? If yes, the security phase covers auth, RLS and encryption. If no, most of it doesn't apply.
- **Motion appetite**: subtle polish, or a 3D centrepiece? Low-end mobile audience?
- **Integrations**: analytics ID, maps, form destination, domain, hosting.
Stop when the answers would no longer change what gets built.
When `superpowers:brainstorming` runs, its one-question-at-a-time style wins; treat this list as ground to cover, not batches.
Offer choices as clickable AskUserQuestion options, never prose bullets. If a short reply (“go”, “1”) would count as approval or pick a fork, or a free-text answer changes a different setting, restate the full resulting rule in one line (or confirm with one question) before dispatching.

### 2 · Brainstorm (`superpowers:brainstorming`)
Follow that skill: offer 2–3 concepts with trade-offs and recommend one. For interactive sites, each concept names its **signature interaction**, the one moving moment people remember (for example "the product assembles in 3D as you scroll"). One strong signature beats ten small effects.
New product name: check the web, GitHub repo names and `<name>.vercel.app` before proposing it.
**Content-driven games:** before the spec is approved, show 3–5 real sample items per round kind and a simulated score range. Users judge content by seeing it; a round kind dropped after building costs a full sweep.
**Extending a project that already has an approved direction:** skip new concepts. Append a dated section to `docs/architecture.md` and new rows to `docs/tasks.md`, reuse `DESIGN.md`, and still show the task table before building.

### 3 · Architecture (`engineering:system-design`)
Write `docs/architecture.md` in the project: pages and routes, components, data model, where secrets live, and the deployment target.
**Default stack** when the user names none: Next.js (App Router) + TypeScript + Tailwind + react-three-fiber/drei for 3D + Motion for UI animation. Add Supabase only if there's real data or auth. Deploy to Vercel. Use whatever already exists in the project rather than this default.
If the project starts as a copy of another, list every copied identity constant in `docs/architecture.md` (name, launch or epoch dates, table and storage prefixes, channel names, domains) and reset each one. Include logic that depends on the launch date (served days, streaks, “today”): before launch, nothing counts as served.
If there is multiplayer, user data or auth, write a one-paragraph **trust model** into `docs/architecture.md`: who can send what, and what the server or host re-checks. Phase 7 then confirms it rather than discovering it.

### 4 · Design direction
0. Start from **one reference design** (`motionsites-web-builder` examples or its MCP) that fits the concept, and name it in `DESIGN.md`. A real reference beats a vague brief.
1. `ecc:taste` / `design-taste-frontend` set the anti-template direction: no generic gradient-hero, three-card AI-slop layout.
2. `ui-ux-pro-max` supplies palette, type pairing and UX rules for this product type.
3. `impeccable` writes `DESIGN.md` (tokens, type scale, spacing, components).
4. `emil-design-eng` sets interaction polish: easing, durations, hover and press states, enter and exit motion.
Default presentation: 2–3 directions on one canvas, same screen and state, palette and type beside each, so the user picks in one word. Games may show this right after the brainstorm.
Output: `DESIGN.md` plus a one-paragraph motion spec (what moves, why, how long, which easing, and the reduced-motion fallback).
Once the user approves `DESIGN.md`, it overrides generic taste rules and design-hook findings. Suppress such findings narrowly, giving that as the reason.

### 5 · Task plan + model routing
Break the work into tasks small enough for one subagent each, and give each task a done-check that can be verified. Pick a model per task with `references/model-routing.md`. Write the table to `docs/tasks.md`:

| Task | Skills for the subagent | Model | Done-check | Est. cost |
|------|------------------------|-------|-----------|-----------|

Give a rough total too. If the session runs well past it (for example, double), tell the user before starting more opus work.

When two tasks meet at a module, write its exact interface into both briefs so they can be built side by side. When several tasks touch one stylesheet, give each its own named, marked block.
Show the table to the user before building, since it decides cost. Give the cost column a unit (for example agent-minutes).
Each task restates the exact values it uses (numbers, names, ranges): a subagent sees only its brief. After a mid-build rule change, update the plan’s constraints and add a “Changes since the brief” block to every dispatch still running or to come.
When a task adds a new variant to an existing field (optional, a new kind, a new status), its brief lists every file that branches on that field (grep it), and its done-check covers each one. Tests for the new feature don't exercise old paths that silently change meaning.

### 6 · Build
Dispatch subagents with the Agent tool and its `model` parameter. Run at most two subagents at once and queue the rest. Tasks that touch the same files run in sequence. Under subagent-driven development never run two implementers; pair an implementer with a reviewer or a small fix on non-overlapping files. Every brief lists the files it may touch and says to stage only those (no `git add -A`). Pick skills per task:
- Page sections, scroll motion and hero video: `motionsites-web-builder`, `emil-design-eng`
- 3D scene: `threejs-fundamentals` plus only the needed ones out of `-geometry`, `-materials`, `-lighting`, `-textures`, `-shaders`, `-animation`, `-interaction`, `-loaders`, `-postprocessing`, `-asset-pipeline`; `threejs-react-three-fiber` for R3F; always `threejs-performance`
- Every UI task also loads `ecc:accessibility`.
- **App/game track:** pure rules and data come first and are built test-first (`superpowers:test-driven-development`). For games, simulate the score distribution and show it to the user before any UI is built.

**Rules for moving components**, because motion is where accessibility and performance break first:
- Honour `prefers-reduced-motion`: replace 3D and parallax with a still image or a crossfade.
- Content and the primary CTA never wait on WebGL. The 3D canvas loads lazily, after first paint.
- Animate only `transform` and `opacity`. Hold 60fps on a mid-range phone, and cap device pixel ratio at 2.
- Every interactive 3D element has a keyboard and screen-reader equivalent.
- Pause animation loops when the tab is hidden or the canvas is off-screen.

**Subagent brief template:**
```
Task: <one task from docs/tasks.md>
Load these skills first: <list>
Context: read docs/architecture.md and DESIGN.md. Touch only: <files>.
You may be resuming: check the current state of your files first. Use your own dev-server port and stop every server you start before reporting.
Rules (Karpathy): state assumptions; simplest working solution; no unrequested features; surgical edits.
Done when: <verifiable check>. Run it and report the evidence.
Report: files changed, check output, open questions. No silent fallbacks.
(A grep done-check lists its expected hits; never split or obfuscate a string to empty a grep.)
```
When a subagent reports back, check its evidence before you mark the task done. A claim without output doesn't count. For visual work, open its screenshots yourself: a visual task with no renders is not done. Cap visual tuning at 3 rounds, then report what remains.
- A task that changes stored data (schema, version, keys) runs the full e2e suite in its done-check, not only unit tests: stored shape leaks into export, import and fixtures.
- Reject a done-check that adds a step a real user wouldn't take (an extra reload, a warm-up visit); report it as a gap instead.
- If a subagent stops early (usage limit, error), resume it with SendMessage once possible; don't spawn a fresh agent for the same task.

### 7 · Harden (`references/security.md`)
Run the security checklist: hide API keys, scan and purge git secrets, RLS, encryption of sensitive data, password hashing, headers. Send a security-review subagent (`ecc:security-reviewer`, opus). Rewriting git history is destructive, so ask the user before running it.

### 8 · Launch checklist (`references/launch-checklist.md`)
Go through all 20 items. Mark each one **done / n/a (why) / blocked on user (what's needed)**. The local-business items apply only to real businesses.

### 9 · Test + debug
- Playwright: smoke tests for each page, primary CTA flow, form submit leading to the thank-you page, 404 route, mobile viewport (375px) with the sticky CTA visible, and `prefers-reduced-motion` emulation.
- Before testing, confirm the server on your port is yours (check the page title). A stale server from another project looks like a broken app.
- For gated pages, the test script reads the key from its local file or env. Never type a secret into a tool call or chat.
- Read the console and network logs. Zero errors is the bar.
- When something fails, use `superpowers:systematic-debugging`: find the root cause before you fix anything.

### 10 · Review + performance
Run these two at a time (the two-agent cap holds here too). The accessibility agent also takes the design score, since both work from the same screenshots:
- **Code review**: `ecc:code-reviewer` (sonnet; opus if it touches auth or data)
- **Performance**: `ecc:performance-optimizer` or a Lighthouse audit. Targets: LCP < 2.5s, CLS < 0.1, INP < 200ms on mobile, and JS shipped on the landing route kept small.
- **Accessibility + design**: `ecc:a11y-architect`. Target: WCAG 2.2 AA. Then score screenshots of the main screens (375 px and desktop) against `motionsites-web-builder` references/review.md. Aim for an average of 8+.
Fix the blocking findings and the two weakest design scores. List the rest in the report.

### 11 · Ship
Commit, then create the repo, push, set the hosting env vars, apply database migrations and deploy. Ask before creating the repo and before applying migrations. Set build-time env vars before the first deploy (Vite inlines `VITE_*` at build). If the CLI is blocked, use the hosting MCP: create the project without deploying, set env, then deploy. Read the live URL from the hosting project's domain list (never assume `<name>.vercel.app` is yours: the plain name may belong to someone else). On that URL, check that every page returns 200, that the CSP and security headers are there, and that dev-only pages return 404. Verify the database from outside with the public key: allowed calls work and denied ones fail.

### 12 · Live E2E in Chrome (`anthropic-skills:chrome-browser`)
Load that skill, open the live URL in a new tab, and walk through it the way a real visitor would: land on the page, scroll through the signature interaction, use the CTA, submit the form, reach the thank-you page, try a bad URL to get the 404, switch to a mobile width, and check the console. Record a GIF of the main flow. Report what you saw, with screenshots of anything wrong. Don't create real records while you're at it: no finished daily scores, no form submissions to real inboxes. If Chrome is unavailable or its screenshots fail twice, run the same walkthrough with Playwright against the live URL and say so.

### 13 · Reskillfy (`references/reskillfy.md`)
Always do this before ending a session, even a short one. Collect lessons from this session, research them, clean them up, and stage them in `LEARNINGS-PENDING.md`. Ask the user which to approve. Merge only the approved ones.

## Change requests mid-build
When the user changes direction partway (a rename, a new look, a new feature):
1. Let in-flight agents finish, or pause the ones whose files the change touches.
2. Update `docs/plan.md` and `docs/tasks.md`.
3. For a rename, sweep every reference: code, copy, table and storage prefixes, channel names, docs and memory.
4. Then resume.
If the request is a new skill or method (for example a premium design pass), fold it into the remaining phases rather than starting over.

## Final report
Use this order: what was built (with the URL) → ship status (repo, deploy, migrations, live checks) → gates passed and any skipped (and why) → launch checklist status → items blocked on the user (real reviews, photos, analytics ID…) → security notes → reskillfy proposals awaiting approval.
