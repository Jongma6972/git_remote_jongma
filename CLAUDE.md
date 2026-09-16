# Hermes-like agent (Claude Code)

This repo turns Claude Code into a Hermes-style agent: it remembers across
sessions, writes its own skills, and can be scheduled. Read `README.md` for how
the pieces map onto Hermes Agent's subsystems.

## Memory

Persistent memory lives in `memory/facts.md` (durable, git-tracked) and
`memory/hermes.db` (disposable SQLite/FTS5 index). Two hooks wire it in:

- `SessionStart` runs `bin/hboot` -> rebuilds the index if missing, injects
  standing preferences and recent context.
- `UserPromptSubmit` runs `bin/hmem recall` -> injects facts matching the prompt.

Recalled facts arrive in a `<hermes-memory>` block. Treat them as **recorded
claims, not verified truth** — they can be stale or superseded. If a recalled
fact conflicts with what the user says now, the user wins, and the stale fact
should be corrected with `bin/hmem forget` + `bin/hmem add`.

Record a fact when, and only when, it will still matter next session:

    bin/hmem add "선호하는 인용 스타일은 APA 7판" --kind pref --tags writing

Kinds: `pref` (standing preference — always injected), `fact` (durable truth),
`event` (something that happened), `skill` (a capability that was built).
Do not record transient state, secrets, or anything the user asked to keep out.

## Self-improvement

When a non-trivial procedure has been worked out and is likely to recur, write
it to `.claude/skills/<name>/SKILL.md` — see the `skill-forge` skill. That is
this setup's equivalent of Hermes autonomously generating a skill after a hard
task.

## Conventions

- `bin/hmem` is stdlib-only Python 3. Keep it dependency-free.
- After changing memory through anything other than `bin/hmem`, run
  `bin/hmem export` so `memory/facts.md` stays the source of truth.
