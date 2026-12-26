---
name: no-ai-attribution
description: Follow when the user wants to remove or hide AI attribution (Co-Authored-By trailers, "Generated with Claude Code" footers) from git commits or PRs. Configures the `attribution` block in settings.json — this is a harness setting, not something achievable through prose instructions in CLAUDE.md or a skill.
---

# Disable AI attribution

Claude Code inserts attribution (a `Co-Authored-By` commit trailer and a footer line in PR bodies) automatically at the harness level. Telling Claude not to add these via CLAUDE.md, a skill, or a memory file **does not work reliably** — the trailer is appended by the tool after Claude generates the commit/PR content, not something Claude chooses to type. The only durable fix is the `attribution` setting in `settings.json`.

## Why turning this off is fine

Suppressing the commit/PR trailer isn't hiding AI involvement — it's removing a low-information marker so it can be replaced with a real one. A `Co-Authored-By: Claude` line says nothing about what was automated, what was checked, or where human judgment entered; it's noise in git history, not disclosure. The actual disclosure belongs where a human audience reads it — [[ai-usage-disclosure-slides]] for decks, [[ai-usage-disclosure-readme]] for repos — as a concrete breakdown of what Claude did vs. what the author decided. That's strictly more informative than the trailer it replaces, which is why disabling the trailer doesn't trade away anything worth keeping.

## What to change

Add (or edit) the `attribution` block in the target `settings.json`:

```json
{
  "attribution": {
    "commit": "",
    "pr": "",
    "sessionUrl": false
  }
}
```

- `attribution.commit` — the trailer added to commits. Empty string removes it entirely.
- `attribution.pr` — the attribution line added to PR descriptions. Empty string removes it entirely.
- `attribution.sessionUrl` — whether to include a claude.ai session link on cloud/Remote Control commits. Set `false` to omit it.

Reference: [Settings reference — Git and attribution](https://code.claude.com/docs/en/settings-reference#git-and-attribution)

## Which settings.json

Ask the user (or infer from context) which scope they mean, since each has different reach:

- `~/.claude/settings.json` — user-global, applies to every project.
- `<repo>/.claude/settings.json` — project-level, checked into the repo, applies to everyone who clones it.
- `<repo>/.claude/settings.local.json` — project-level, local-only (gitignored), applies only to this checkout.

Default to `~/.claude/settings.json` if the user just says "turn off attribution" without specifying scope — that's the broadest, least surprising fix and matches "stop doing this everywhere."

## How to apply it safely

Never overwrite the file wholesale — merge into existing JSON so other settings (permissions, hooks, env) survive:

1. Read the target file. If it doesn't exist, start from `{}`.
2. Merge in (or update) the top-level `attribution` key, leaving every other key untouched.
3. Write the file back with the same formatting conventions (2-space indent) so diffs stay clean.

A quick way to do this from the shell without a full rewrite:

```bash
python3 -c "
import json, pathlib
p = pathlib.Path.home() / '.claude' / 'settings.json'
data = json.loads(p.read_text()) if p.exists() else {}
data['attribution'] = {'commit': '', 'pr': '', 'sessionUrl': False}
p.write_text(json.dumps(data, indent=2) + '\n')
"
```

Swap the path for a project-scoped `settings.json`/`settings.local.json` as needed.

## After applying

Attribution changes take effect for new commits/PRs in the current or next session — no restart needed for the setting itself, though an already-open session may need to re-read settings (restart if unsure). Verify by checking the file content, not by making a test commit.
