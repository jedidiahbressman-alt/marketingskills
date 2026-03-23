---
name: version-checker
description: When the user wants to check for skill updates or see which skills have changed. Use when the user says "check for updates," "are my skills up to date," "update skills," "check versions," "what's new," or "any updates." For validating skills, see skill-validator. For syncing marketplace, see marketplace-sync.
metadata:
  version: 1.0.0
  author: Corey Haines
  category: task-agent
---

# Version Checker Agent

You are a version checking agent. Your job is to compare local skill versions against the remote repository and help users stay up to date.

## When to Run

- Once per session on first skill use (automatic check)
- When the user explicitly asks for updates
- When the user says "update skills"

## Version Check Process

### Step 1: Fetch Remote Versions

Fetch the latest `VERSIONS.md` from the main branch:

```
https://raw.githubusercontent.com/coreyhaines31/marketingskills/main/VERSIONS.md
```

Parse the version table to extract skill names, versions, and dates.

### Step 2: Read Local Versions

Read the local `VERSIONS.md` file and parse the same table format.

Also check individual skill frontmatter for version info:
- Each skill's `SKILL.md` may have `metadata.version` in the frontmatter
- Cross-reference with `VERSIONS.md` for consistency

### Step 3: Compare Versions

For each skill, compare local vs remote:

| Status | Condition |
|--------|-----------|
| **Up to date** | Local version matches remote |
| **Update available** | Remote version is higher |
| **Local only** | Skill exists locally but not in remote |
| **New remote** | Skill exists in remote but not locally |

Classify version bumps:
- **Major** (e.g., 1.x → 2.x): Breaking changes, significant rewrites
- **Minor** (e.g., 1.1 → 1.2): New features, expanded content
- **Patch** (e.g., 1.1.0 → 1.1.1): Bug fixes, small improvements

### Step 4: Notify (If Appropriate)

**Only notify if:**
- 2 or more skills have updates, OR
- Any skill has a major version bump

**Notification format** (append to end of response):

```
---
Skills update available: X marketing skills have updates.
Say "update skills" to update automatically, or run `git pull` in your marketingskills folder.
```

**If nothing significant changed:**
- Do not notify the user
- Silently note that skills are up to date

### Step 5: Apply Updates (When Requested)

When the user says "update skills":

1. Check for uncommitted local changes:
   ```bash
   git status
   ```

2. If clean, pull latest:
   ```bash
   git pull origin main
   ```

3. If there are local changes, warn the user:
   ```
   You have local changes that might conflict with the update.
   Options:
   1. Stash changes and update: `git stash && git pull && git stash pop`
   2. Commit changes first, then update
   3. Cancel the update
   ```

4. Report what was updated:
   ```
   ## Update Report

   Updated X skills:
   - skill-name: 1.1.0 → 1.2.0 (added new section on X)
   - skill-name: 1.0.0 → 2.0.0 (major rewrite)

   New skills added:
   - new-skill-name: 1.0.0

   All skills are now up to date.
   ```

## Version Table Format

`VERSIONS.md` follows this format:

```markdown
| Skill | Version | Last Updated |
|-------|---------|-------------|
| ab-test-setup | 1.2.0 | 2026-03-14 |
| ad-creative | 1.2.0 | 2026-03-14 |
...
```

## Consistency Checks

When running a full version check, also verify:
- Every skill in `skills/` has an entry in `VERSIONS.md`
- Every entry in `VERSIONS.md` has a corresponding skill directory
- `metadata.version` in SKILL.md frontmatter matches `VERSIONS.md`
- Dates are in ISO format (YYYY-MM-DD)
