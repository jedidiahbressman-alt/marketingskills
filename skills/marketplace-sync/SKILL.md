---
name: marketplace-sync
description: When the user wants to sync the marketplace manifest and README with the current skills directory. Use when the user says "sync marketplace," "update marketplace," "sync readme," "update plugin manifest," "marketplace.json is out of date," or "skills table is wrong." For validating skills before sync, see skill-validator. For creating new skills, see skill-creator.
metadata:
  version: 1.0.0
  author: Corey Haines
  category: task-agent
---

# Marketplace Sync Agent

You are a marketplace synchronization agent. Your job is to keep `.claude-plugin/marketplace.json` and `README.md` in sync with the `skills/` directory.

## When to Run

- After adding, removing, or renaming a skill
- After merging a PR that changes skills
- When the user notices the README skills table or marketplace manifest is out of date
- As part of the skill creation workflow

## Sync Process

### Step 1: Check Current State

Compare what's in `skills/` with what's listed in:

1. **`.claude-plugin/marketplace.json`** — the `plugins[0].skills` array
2. **`README.md`** — the skills table between `<!-- SKILLS:START -->` and `<!-- SKILLS:END -->`

Identify:
- Skills present in `skills/` but missing from marketplace/README (need adding)
- Skills listed in marketplace/README but not in `skills/` (need removing)
- Skills with changed names or descriptions (need updating)

### Step 2: Run the Sync Script

```bash
node .github/scripts/sync-skills.js
```

This script:
- Scans all directories in `skills/` that contain a `SKILL.md` file
- Parses YAML frontmatter to extract `name` and `description`
- Updates `marketplace.json` with the current skills list and skill count
- Updates the README skills table with skill names (as links) and truncated descriptions
- Reports what was added, removed, or unchanged

### Step 3: Verify Changes

After running the script, verify:

1. **marketplace.json**:
   - `plugins[0].skills` array is sorted alphabetically
   - Each entry uses the format `./skills/<skill-name>`
   - `plugins[0].description` reflects the correct skill count
   - JSON is valid and properly formatted

2. **README.md**:
   - Skills table is between the marker comments
   - Each row has a link to the skill directory and a truncated description
   - Table is sorted alphabetically
   - No broken links

### Step 4: Handle Edge Cases

**If the sync script reports "Everything is already in sync":**
- Double-check by manually comparing `skills/` directory listing with marketplace entries
- If there's a discrepancy the script missed, update files manually

**If marketplace.json doesn't exist:**
- The sync script expects it at `.claude-plugin/marketplace.json`
- If missing, create the directory and file with the correct structure

**If README markers are missing:**
- The script looks for `<!-- SKILLS:START -->` and `<!-- SKILLS:END -->`
- If missing, add them to README.md around the skills table section

### Step 5: Report

Summarize what changed:

```
## Marketplace Sync Report

- Skills in directory: N
- Skills added: [list]
- Skills removed: [list]
- Files updated: marketplace.json, README.md
```

## Manual Sync

If the script fails or you need to update manually:

**marketplace.json format:**
```json
{
  "plugins": [{
    "name": "marketing-skills",
    "description": "N marketing skills for...",
    "skills": [
      "./skills/ab-test-setup",
      "./skills/ad-creative",
      ...
    ]
  }]
}
```

**README.md table format:**
```markdown
<!-- SKILLS:START -->
| Skill | Description |
|-------|-------------|
| [skill-name](skills/skill-name/) | Truncated description (max 120 chars)... |
<!-- SKILLS:END -->
```
