---
name: shared-workspace-rig
description: "Mount a zero-dependency Markdown blackboard (.Shared Workspace/) so Codex, Antigravity, Claude Code, Cursor and humans share durable state across ephemeral sessions - non-destructive bootstrap, thin pointers in AGENTS.md and CLAUDE.md, and a Read -> Work -> Sync daily loop with two-zone write isolation and five-tier evidence tagging. Use when asked to 'set up a shared workspace', 'let multiple agents share context', 'decouple project context from chat sessions', or 'import existing repo progress into a blackboard'. RIG layer over ClencyX/agent-shared-workspace."
---

# Shared Workspace (RIG layer over ClencyX/agent-shared-workspace)

A zero-dependency **Markdown Blackboard Architecture** in a `.Shared Workspace/` folder,
built for reliable **cross-agent handoff** and **decoupling context from ephemeral
models**. It mounts non-destructively via thin pointers in `AGENTS.md` and `CLAUDE.md`, so
Codex, Antigravity, Claude Code and Cursor can share verified state, read-only review
findings and dead-end pitfalls on disk — with no background daemons and no CLI wrapper
coupling.

Upstream's protocol, templates and skill are untouched. Only `rig/` is RIG-owned.

- Fork: `https://github.com/mrodgersjs-web/agent-shared-workspace` (fork of `ClencyX/agent-shared-workspace`, MIT)
- Upstream pinned: `57cb928`
- Protocol version: v1.0
- Upstream also ships a Chinese variant of the whole protocol

## Why it exists — the three problems upstream names

1. **The Human Clipboard Bottleneck.** Developers combine agents for what each does best.
   Session histories are siloed in proprietary local databases, so the human becomes a
   manual copy-paste router across windows.
2. **Rule Drift & Repeated Pitfalls.** As a thread grows, context compaction blurs
   earlier constraints. Starting a clean thread or switching models **wipes out negative
   knowledge** — why a library deadlocked on Windows, why a schema change was rejected
   two days ago — so the next session walks into the same trap.
3. **Why not CLI-to-CLI auto-invocation first?** Having agent A spawn agent B's CLI in a
   hidden subprocess loop brings heavy configuration coupling, opaque token burn, nested
   sandbox/approval friction, and real rate-limiting and automated-abuse false-positive
   concerns. A passive, file-based blackboard on local disk gets asynchronous
   collaboration with **zero daemons and complete human transparency**.

That third point is upstream being careful about the same thing RIG is careful about:
**a spawn loop is a different risk class from a file.**

## The three triggers

1. **Workspace Present** — the project root has `.Shared Workspace/` with
   `PROTOCOL.md` + `INDEX.md` (or the Chinese equivalents).
2. **Bootstrap Requested** — the user asks to initialise a multi-agent shared workspace,
   set up cross-agent memory/handoffs, or decouple project context from chat sessions.
3. **Brownfield Migration** — the user asks to audit and import existing repo progress or
   prior agent sessions into `.Shared Workspace/tasks/`.

## The non-destructive bootstrap

The rule that matters: **never overwrite or delete existing rules** in the project's
`AGENTS.md` or `CLAUDE.md`. If `AGENTS.md` exists, prepend or append the thin pointer
block (`AGENTS.snippet.md`) separated by `---`, keeping every existing project rule
intact. If it does not exist, create it with the pointer snippet.

**Never move or reorganize host project files.** All code and deliverables stay in their
original directories. For brownfield repos, `MIGRATION_AND_ACCEPTANCE.md` is strictly
read-only outside `.Shared Workspace/`.

## The daily loop: Read, Work, Sync

**Read** — use explicit paths. `.Shared Workspace` starts with a dot and contains a
space, so `rg` and `fd` often skip it by default. Route selectively from the index and
read only the matching `TASK-XXX` file.

**Human priority.** Direct user edits and `[Human Note]` directives carry **highest
priority** — never revert or silently overwrite them. If target files on disk changed
more recently than the latest task log timestamp, **inspect live disk first** rather
than trusting a stale snapshot.

**The session lookup boundary** (protocol v1.0): for a routine handoff use L1 (the
global index) to select a task, then read L2 (its snapshot, human notes and
chronological log), and start work from L2. L3 is a pointer to the original local
session. **Never load `.jsonl` or `.jsonl.zst` during routine handoffs.** Consult the
source only when a source is marked `[Missing Source / To Verify]`, when accounts
conflict, or when a human asks for the original wording.

**Work** — respect turn boundaries. If the user asked for research, code review or
diagnosis only, host source files stay strictly read-only.

**Sync** — MUST sync on any code/config/doc change, any build/test verification, **or a
zero-file-change discovery** (research trade-offs, review findings, root-cause
diagnostics, failed attempts, mid-flight blockers). Skip sync only for pure Q&A that
produced zero changes, zero verification facts, zero findings and zero status changes.
That is the **zero-noise rule**.

**Two-zone write isolation** — the bottom zone of `tasks/TASK-XXX_*.md` is
**append-only**, in chronological order. Do **not** edit, compress, truncate or delete
prior entries written by humans or other agents.

## When to reach for it

- Several agents across different harnesses need to share durable state.
- You want negative knowledge (dead ends, why something was rejected) to survive a
  context compaction or a model switch.
- You want a blackboard with **no daemon and no subprocess spawn loop**.

## When not to

- You need signed grants, budgets or an audit log. Use `/network-ai-rig`.
- You need a team-level organisation model with disagreements and approvals. Use
  `/risen-blackboard-rig`.
- You want a staged pipeline with review gates. Use `/icm-spec-rig`.
- The project is single-agent. A chat transcript is enough.

## RIG gates (binding)

- **Gate-D.** Writing into `.Shared Workspace/` is internal and needs no gate. But
  anything that **leaves the machine** — publishing, sending, posting — stays
  `DRAFT_ONLY_AWAITING_MIKE` with `send_executed=false`. Source:
  `~/.aside/u/0/doctrine/outward-actions.md`.
- **Jev before done.** Run the hosted `rig-s1gate` check on the artifact before calling
  work finished. A classifier that cannot be reached means DEFERRED, never
  self-certified. Source: `~/.aside/u/0/doctrine/jev-and-verification.md`.
- **No secrets in the blackboard.** Task logs, findings and dead-end notes are committed
  files. Keychain names only; never print or store raw keys. Source:
  `~/.aside/u/0/doctrine/models-and-secrets.md`.
- **Proof-or-it-didn't-happen.** A done-claim is bound to the read-back of the actual
  task file, taken through a different path than the one that wrote it. Source:
  `~/.aside/u/0/AGENTS.md`, "Done is proven by output/path/read-back".

## RIG traps

- **The dot-and-space path is invisible to normal search.** `rg` and `fd` skip
  `.Shared Workspace/` by default. Always use explicit paths. This is upstream's own
  warning and it is the most common way the protocol silently fails.
- **Human notes are untouchable.** Never revert or overwrite a `[Human Note]`. The
  append-only bottom zone exists for the same reason.
- **Disk beats the log.** If a file on disk is newer than the task log, the file is
  truth. A stale snapshot assumption is how agents "restore" deleted work.
- **Never load the raw session transcripts for routine handoffs.** That is the context
  blow-up the L2/L3 boundary exists to prevent.
- **A zero-file-change discovery still gets synced.** Research findings and dead ends
  are the negative knowledge that survives compaction. Not syncing them is how the next
  session repeats the trap.
- **Do not restructure the host repo.** The blackboard is a pointer layer over the
  project, not a replacement for its layout.
- **Do not run it next to another blackboard tool on the same tree.** `network-ai`,
  `Risen-Learning` and this one each want to be the shared state.

## Files

| Path | What it is |
|------|------------|
| `skills/shared-workspace/SKILL.md` | Upstream's skill. Read it first |
| `template/en/`, `template/zh-CN/` | The two language variants of `.Shared Workspace/` |
| `llms.txt` | Structured four-step self-bootstrap instructions for agents |
| `AGENTS.md` | Upstream's own pointer and bootstrap entry |
| `docs/AGENT_LOADING_MATRIX.md` | Which agent reads what |
| `docs/LANDSCAPE_AND_REFERENCES.md` | The surrounding protocol landscape |
| `examples/synthetic-project/` | A worked example |
| `rig/SKILL.md` | This layer |

## Terms

- **`.Shared Workspace/`** — the Markdown blackboard folder at the project root.
- **Thin pointer** — the small block added to `AGENTS.md`/`CLAUDE.md` that points at the
  blackboard without displacing existing rules.
- **L1 / L2 / L3** — the lookup levels: global index, task snapshot, raw session
  pointer.
- **Two-zone isolation** — the editable top of a task file and the append-only log at
  the bottom.
- **Zero-noise rule** — skip the sync only when nothing changed, nothing was verified,
  nothing was found and no status moved.
- **Negative knowledge** — the record of dead ends, kept so they are not repeated.

## Limits

- Local disk only. It cannot coordinate across machines without a shared mount.
- It is markdown and templates. There is no schema validation and no script-backed
  checker, so a wrong task file is only caught by a reader.
- The L2/L3 boundary assumes the host's session files are reachable. Where they are
  not, the protocol records the ID as `[Path unverified]` and moves on.
- The Chinese variant is a full translation, not an alias. Pick one and keep the
  project's documentation language consistent.
- This layer documents and installs the skill. It does not host it; the fork is the
  source of truth for file contents.

## Sources

- `SKILL.md` — the three triggers, the non-destructive bootstrap with the
  "NEVER overwrite or delete existing rules" rule, the Read/Work/Sync loop, the
  explicit-path warning for the dot-and-space folder, human priority and disk reality,
  the L1/L2/L3 session lookup boundary, the MUST-sync and zero-noise rules, the
  chronological TASK-ID rule, and two-zone write isolation
- `README.md` — the three creation motivations, the human clipboard bottleneck, rule
  drift and lost negative knowledge, the why-not-CLI-auto-invocation argument, and the
  zero-daemon claim
- `llms.txt` — the four-step self-bootstrap instructions
- `docs/AGENT_LOADING_MATRIX.md` — which agent loads which file
- `LICENSE` — MIT
- RIG gates | `~/.aside/u/0/doctrine/outward-actions.md`;
  `~/.aside/u/0/doctrine/jev-and-verification.md`;
  `~/.aside/u/0/doctrine/models-and-secrets.md`; `~/.aside/u/0/AGENTS.md`
- Fork provenance | <https://github.com/mrodgersjs-web/agent-shared-workspace> at
  `57cb928`; upstream <https://github.com/ClencyX/agent-shared-workspace> at `57cb928`;
  both MIT
