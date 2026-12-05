# Reskillfy: improving this skill after each session

The skill should get better from real use without drifting on one-off noise. Lessons go through three steps (collect → research → clean), then the user's approval, and only then into the skill.

## 1. Collect
Look back over the session for concrete evidence:
- the user corrected you or a subagent ("no, not like that", a rejected design, an undone change)
- a gate failed, or a check caught a bug that the build step should have prevented
- a subagent failed twice, or a model-routing choice was clearly wrong (too weak, or overkill)
- something worked noticeably well and should become the default
- a step that took a lot of time without adding value

For each, write down **what happened** (quote or file path), **what the skill told you to do**, and **what should change**.

## 2. Research
For each candidate:
- Is it general, or specific to this one project? Project quirks belong in the project's own docs, not here.
- Check it against current docs (Context7, `ecc:docs-lookup`, official docs or web search) when it's a technical claim, such as an API, library behaviour or a performance number.
- Does it contradict an existing rule? If so, explain which one wins and why.
Drop any candidate that doesn't survive.

## 3. Clean
- Write it as a short general rule with its reason, not as a story about the session.
- Remove names, URLs, keys and other private details.
- Merge it with any similar existing lesson instead of adding a near-duplicate.
- Prefer changing or deleting an existing line over adding a new one, to keep the skill short.

## 4. Stage
Append each lesson to `LEARNINGS-PENDING.md` in this skill folder:
```
## <date> · <short title>
Evidence: <what happened in the session>
Proposed change: <exact text to add, edit or delete, and in which file>
Why: <reason it generalises>
Researched: <source or check done>
```
Then ask the user (AskUserQuestion, multi-select) which proposals to approve.

## 5. Merge (only approved items)
- Apply the approved change to `SKILL.md`, a reference file, or `LEARNINGS.md` (for small rules of thumb).
- Remove it from `LEARNINGS-PENDING.md`. Add one line to `CHANGELOG.md`: date, change, evidence.
- Rejected items are deleted from pending, with a one-line note in `CHANGELOG.md` so the same idea isn't proposed again.
- Keep `SKILL.md` under ~300 lines. If it grows past that, move detail into `references/`.
