# Model routing

Pick the cheapest model that will get the task right the first time. A failed cheap run followed by a retry costs more than one correct run on a bigger model.

| Model (`Agent` → `model`) | Use for | Examples |
|---|---|---|
| `haiku` | Mechanical work with a clear spec, where little can go wrong | robots.txt, sitemap, meta tags and titles, alt-text pass, copying tokens into Tailwind config, renaming, running a test suite and reporting results |
| `sonnet` | Standard building: one component or page with a clear design | page sections, forms plus the thank-you page, the 404 page, scroll animations, Playwright tests, code review, FAQ/schema markup |
| `opus` | Ambiguous, cross-cutting or high-stakes work | architecture, custom shaders and complex R3F scenes, auth/RLS/encryption, security review, bugs where the first fix failed, performance work on a 3D scene |

With subagent-driven development: `haiku` only when the brief contains the exact code, or for a scoped re-review of a small fix diff. Implementers working from prose start at `sonnet` (cheap models take 2–3× the turns on multi-step work). The brainstorm builder check runs on `sonnet`.

Move a task up one tier when:
- it touches auth, payments, user data or secrets
- the previous attempt failed or the subagent reported doubts
- it spans more than ~3 files or two systems (for example UI plus database)

Move it down a tier when the task is a repeat of something already done once in this session with a template to copy.

Write the chosen model and a one-word reason in `docs/tasks.md` so the user can see where the cost goes. If a subagent fails twice on the same task, stop, find the root cause yourself, and re-brief. Don't just retry on a bigger model.
