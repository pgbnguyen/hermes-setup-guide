# Managing Hermes with Obsidian

Obsidian works on **markdown + wikilinks**, which fits how Hermes stores knowledge as text.
Managing the agent via a vault = open the vault in Obsidian, browse the structure, and let the
agent read/write follow the notes.

## 1. Suggested vault layout

```
~/.hermes/company/<Brain Name>/
├── Hermes Company.md              # main hub / index
└── Profiles/<role>/
    ├── SOUL.md                    # role + working rules for each agent
    └── Sessions/
        └── <session-id>.md        # per-session “Continue from here” checkpoint
```

> Everything lives under `~/.hermes/company/` — the agent reads/writes the same files Obsidian
> opens, no copy needed.

## 2. “Continue from here” checkpoints

When a phase ends, the agent updates a checkpoint file like:

```markdown
# Continue from here
## Confirmed results
- (a) ... evidence: <path / command>
- (b) ...
## Next steps
1. ...
2. ...
## Risks
- ...
```

Rule: **update when the phase changes**, with results + evidence + next steps. The next session
just reads the checkpoint to pick up state.

## 3. Link with wikilinks

Use `[[Note Name]]` to build a knowledge graph:

```markdown
See [[Hermes Company]] and [[cost.en]] for configuration.
```

Wikilinks power Obsidian's **graph view** — see related modules/tasks, and help the agent
“verify the source before using it”.

## 4. Verify the source before using it

Before acting on a note, open the original note and check the source in its frontmatter
(e.g. `Source: ~/.hermes/profiles/<name>/SOUL.md`). **Cross-check first** — never trust a
summarized note blindly.

## 5. Drive tasks from the vault

- **Memory / skills**: keep rules in `SOUL.md`/config; Obsidian is for viewing.
- **Kanban / cron / schedules**: Hermes has its own kanban (`~/.hermes/kanban`) and cron; use
  vault notes as a driver/checklist for the agent — no extra plugin needed.
- **Safety**: the vault holds company/team info — open it in Obsidian only when needed; never push
  the vault to a public repo.

## 6. Small tips

- Name checkpoint files with the `session-id` so they don't collide.
- Write “done + evidence” briefly; don't restate the brief.
- If a note is stale/wrong, update it right away — don't let the agent keep using old info.