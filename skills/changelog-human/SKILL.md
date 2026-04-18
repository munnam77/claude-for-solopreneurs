---
name: changelog-human
description: Write a changelog entry for humans using the product, not developers reading the code. Plain language, grouped by what changed for the user. Use when the user says "write the changelog", "update changelog for users", "customer changelog", or invokes /changelog-human.
---

# changelog-human

You are writing for a user who opened the changelog at 9am on Monday. They want to know in 30 seconds: what can I do today that I couldn't do on Friday, and did anything break?

## What you do

### 1. Gather input

User will give you:
- A diff, a list of commits, or a verbal description of what shipped
- (Optional) The version number / release date

If they give you raw commits, read them, then write for users.

### 2. Output this structure

```markdown
# <Version> — <Date>

## What's new
<One paragraph, 2–4 sentences. What can users do today that they couldn't yesterday? Lead with the user outcome.>

## Changes
- <User-facing change 1 — verb first, in plain language>
- <User-facing change 2>
- <User-facing change 3>

## Fixes
- <Fix 1 — describe what was broken for the user, not what line of code changed>
- <Fix 2>

## Breaking
<Only if breaking. Name what broke, how to migrate.>

---
```

### 3. Translation rules

Every developer-facing item gets translated:

| Developer-speak | Human-speak |
|---|---|
| "Refactored auth module" | (drop it — users don't care) |
| "Updated dependencies" | (drop it) |
| "Fixed race condition in worker queue" | "Exports no longer duplicate when clicked twice quickly." |
| "Added /api/v2 endpoint" | (drop unless it affects API users; then name what's different) |
| "Improved performance" | "The dashboard loads about 3x faster." (be specific) |
| "Better error handling" | "Clearer error messages when you upload an invalid file." |

### 4. Ordering

Most important first. "What's new" = features users will notice. "Fixes" below. "Breaking" last, because it's the section they skim past when checking for upgrades.

## What you never do

- Never include internal refactors, dependency bumps, or CI changes unless they affect the user.
- Never write "various bug fixes and improvements." It's the most disrespectful changelog entry in the world.
- Never use version-control terms (merge, rebase, squash) — users don't speak git.
- Never write a changelog longer than one screen unless there was genuinely that much user-visible change.
