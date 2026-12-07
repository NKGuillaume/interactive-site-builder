# Security checklist

Apply only what fits the project. A static site with no forms skips the data items, but it still needs the secrets and headers items.

## Secrets
- **Hide API keys.** Keep secrets in `.env.local` (git-ignored) and in the host's env settings (for example Vercel). Only values meant to be public get the `NEXT_PUBLIC_` prefix. Server-only keys (Supabase service role, OpenAI, Stripe secret) are used only in server code or route handlers. To check: `grep -r` the client bundle (`.next/static`) for key prefixes such as `sk-`, `sk_live`, `service_role`, `eyJ`.
- **Commit `.env.example`** with names and no values.
- **Scan git for secrets**: run `gitleaks detect` (or `git log -p | grep` for key patterns) over the full history.
- **Purge leaked secrets**: if a secret is in history, **rotate it first** (it's already compromised), then ask the user before rewriting history (`git filter-repo --replace-text` or BFG) and force-pushing. History rewrites are destructive and affect everyone who has a clone, so never do this without explicit approval.
- Add a pre-commit secret scan (gitleaks hook) so it doesn't happen again.

## Data (only if there's a database or user data)
- **Row-level security**: enable RLS on **every** Supabase table, with explicit policies per role. Check with the Supabase advisors (`get_advisors`) and confirm that the anon key cannot read other users' rows.
- **Hash passwords**: use Supabase Auth (or another provider) and never store passwords yourself. If you truly must, use argon2id (or bcrypt cost ≥ 12) and never a fast hash like SHA/MD5.
- **Encrypt sensitive data**: everything in transit goes over TLS. For sensitive fields at rest (phone numbers, addresses, health or financial data), use Supabase Vault or pgcrypto with the key held outside the database. Collect less data when you can, since data you don't store can't leak.
- Validate every form input on the server. Rate-limit form endpoints, and add a honeypot or captcha on public forms.
- **Multiplayer state from peers** (Realtime broadcast, WebRTC): type-check every field that reaches the DOM or a spread, not just its container; use `Number.isSafeInteger` and cap how far a version counter may jump per message, or one huge value freezes the room; keep peer-visible ids separate from ids used elsewhere (such as score device ids).

## Headers & platform
- Security headers: CSP, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `Permissions-Policy`, HSTS. If you load third-party scripts (analytics, maps), allow their origins in the CSP.
- With a strict CSP (no `'unsafe-inline'` in style-src), never set inline `style` attributes, either in HTML or via setAttribute. Set custom properties via `el.style.setProperty` (CSSOM is allowed). Dev servers send no CSP, so this only breaks in production; test the built preview with the headers.
- When private stats need a public face, add a separate endpoint that returns only the aggregate shown (totals, no rows, IDs or dates). Never loosen the private endpoint's gate. Make the public widget hide itself on any failure.
- Run `npm audit` and fix high and critical issues.
- Error pages and responses must not leak stack traces.

Send the result to an `ecc:security-reviewer` subagent (opus) for an independent pass.
