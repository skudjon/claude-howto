# Boris Cherny's 15 Claude Code Tips — Cheat Sheet

> Boris Cherny (creator of Claude Code) shared 15 features he uses day-to-day.
> Source: https://x.com/bcherny/status/2038454336355999749

---

## Quick Reference

| # | Feature | Command / Where |
|---|---------|----------------|
| 1 | Mobile app | Claude iOS/Android app → Code tab (left sidebar) |
| 2 | Session teleportation | `claude --teleport` / `/teleport` · `/remote-control` |
| 3 | Loop & schedule | `/loop 5m /skill-name` · `/schedule` |
| 4 | Hooks | `~/.claude/settings.json` → hooks config |
| 5 | Cowork Dispatch | Claude Desktop app → Cowork |
| 6 | Chrome extension | Install extension → Claude sees your browser |
| 7 | Desktop web server testing | Claude Desktop app (built-in browser) |
| 8 | Session forking | `/branch` · `claude --resume <id> --fork-session` |
| 9 | `/btw` side queries | `/btw <quick question>` |
| 10 | Git worktrees | `claude -w` |
| 11 | `/batch` | `/batch` — fans out to worktree agents |
| 12 | `--bare` flag | `claude --bare -p "..."` |
| 13 | CLAUDE.md tips | Keep < 1 000 tokens; use subdirectory files |
| 14 | Custom agents | `.claude/agents/<name>.md` · `claude --agent=<name>` |
| 15 | `/voice` | `/voice` (hold space to speak) |

---

## Details

### 1. Mobile App
Full Claude Code experience in the iOS/Android Claude app.
- Open the **Code tab** in the left sidebar.

### 2. Session Teleportation
Move sessions between devices / environments.

```bash
# Pull a cloud session to your local terminal
claude --teleport
# or from inside a session:
/teleport

# Control a local session from your phone or browser
/remote-control
```

> **Tip:** Enable *"Enable Remote Control for all sessions"* permanently in `/config`.

### 3. `/loop` and `/schedule`
Run a task on repeat for up to a week.

```bash
/loop 5m /babysit          # code review, rebases, shepherd PRs
/loop 30m /slack-feedback  # create PRs from Slack feedback
/loop /post-merge-sweeper  # catch post-merge review comments
/loop 1h /pr-pruner        # close stale PRs
```

**Recipe:** turn workflows into skills → loop the skills.

### 4. Hooks
Deterministic logic fired during the agent lifecycle.

| Hook | Use case |
|------|----------|
| `SessionStart` | Dynamically load context each session |
| `PreToolUse` | Log every bash command |
| `PermissionRequest` | Route permission prompts to WhatsApp |
| `Stop` | Poke Claude to keep going when it stops early |

Configure in `~/.claude/settings.json` (user) or `.claude/settings.json` (project).

> **Hot tip:** The `Stop` hook alone is worth it if Claude stopping mid-task drives you crazy.

### 5. Cowork Dispatch
Secure remote control for the Claude Desktop app.
- Uses your MCPs, browser, and computer (with permission).
- Boris uses it for Slack, email, and file management when away from his laptop.

### 6. Chrome Extension
Gives Claude visibility into what it's building.

- Without it, Claude codes UI blind.
- Install the extension → Claude can look at the browser and iterate until the UI looks right.
- Boris rates it above equivalent MCPs for frontend work.

### 7. Desktop App Web Server Testing
Claude Desktop auto-starts your dev server and tests it in a built-in browser.
- CLI / VS Code can approximate this with the Chrome extension, but Desktop bundles it natively.

### 8. Session Forking
Create diverging branches of a conversation.

```bash
# From inside a session — creates a branch
/branch

# Resume the original session
claude -r <session-id>

# Fork on resume from CLI
claude --resume <session-id> --fork-session
```

### 9. `/btw` — Side Queries
Ask a quick question without derailing the agent.

```
/btw how do I spell dachshund?
```

Claude answers, then picks up exactly where it left off.

### 10. Git Worktrees (`-w`)
Run dozens of parallel Claude sessions in the same repo.

```bash
claude -w           # spin up a new worktree automatically
```

Each worktree is isolated — no conflicts between parallel sessions.

### 11. `/batch`
Fan work out to hundreds or thousands of worktree agents in one command.

```
/batch
```

Good for: migrations, bulk refactors, mass test generation — anything parallelisable.

### 12. `--bare` Flag
Skip auto-loading CLAUDE.md, settings, and MCPs on startup.

```bash
claude --bare -p "your prompt"
```

- Up to **10× faster** init.
- Best for scripting and CI pipelines where full context isn't needed.

### 13. CLAUDE.md Tips

| Rule | Detail |
|------|--------|
| Keep it short | Under **1 000 tokens** |
| Only essentials | Include only what Claude needs on *every* turn |
| Subdirectory files | Put context that's only relevant in a subfolder into `subfolder/CLAUDE.md` — it loads only when that folder is in scope |

### 14. Custom Agents (`--agent`)
Define specialised agents with restricted tools, custom descriptions, and specific models.

```bash
# Create agent definition
.claude/agents/<name>.md

# Run it
claude --agent=<name>
```

Good for: read-only agents, specialised reviewers, domain-specific workflows.

### 15. `/voice`
Do your coding by talking.

```bash
/voice          # CLI: hold Space to speak
```

- Voice button in Desktop app.
- Or just use iOS dictation.
- Boris says he does *most* of his coding this way.

---

## Boris's Automation Stack (copy-paste ready)

```bash
/loop 5m /babysit
/loop 30m /slack-feedback
/loop /post-merge-sweeper
/loop 1h /pr-pruner
```
