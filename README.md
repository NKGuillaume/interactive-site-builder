# interactive-site-builder

A Claude Code skill that builds interactive, animated websites (3D, three.js / react-three-fiber, motion) end to end. A main agent:

1. interviews you to find gaps in the idea, then brainstorms concepts
2. designs the architecture and visual direction
3. splits the work into tasks and gives each one to a subagent, picking the model (Haiku / Sonnet / Opus) by task complexity
4. hardens security (secrets, git-secret purge, row-level security, encryption, password hashing)
5. runs a 20-item launch/SEO checklist, Playwright tests, code/performance/accessibility reviews
6. checks the live site end to end in Chrome
7. proposes researched improvements to itself after each session, which you approve before they're merged

## Install

```bash
git clone https://github.com/NKGuillaume/interactive-site-builder ~/.claude/skills/interactive-site-builder
```

Then ask Claude Code to build a site, or run `/interactive-site-builder`.

## Works best with

The workflow calls these skills and tools, so install them for the full experience: `ecc:plan`, `superpowers:brainstorming`, `ecc:taste`, `ui-ux-pro-max`, `impeccable`, `emil-design-eng`, `motionsites-web-builder`, the `threejs-*` pack, `ecc:accessibility`, `engineering:system-design`, `andrej-karpathy-skills:karpathy-guidelines`, `anthropic-skills:chrome-browser`, and the Playwright MCP.

## Files

- `SKILL.md`: the workflow
- `references/`: model routing, security, launch checklist, self-improvement process
- `LEARNINGS.md`: approved lessons from past sessions
- `LEARNINGS-PENDING.md`: proposed lessons awaiting approval
- `CHANGELOG.md`: history of changes to the skill
