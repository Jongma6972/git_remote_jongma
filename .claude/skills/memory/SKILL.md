---
name: memory
description: Record, recall, and correct long-term facts about the user and their projects using bin/hmem. Use when the user states a durable preference or decision ("앞으로는 ~로 해줘", "기억해둬"), when they ask what you remember, when a recalled fact turns out to be wrong or outdated, or when starting work that likely has prior context worth looking up.
---

# Persistent memory

`bin/hmem` is a SQLite+FTS5 fact store with a git-tracked Markdown mirror.
Hooks already inject relevant facts automatically — this skill covers the
writes and the corrections, which hooks cannot do.

## Write

    bin/hmem add "<one self-contained sentence>" --kind <pref|fact|event|skill> --tags <a,b>

One fact per row, written so it still parses with zero surrounding context.
"그 저널" is useless six weeks from now; "소비자학연구" is not.

**Record:** standing preferences, project constants, decisions and their
rationale, recurring deadlines, named entities the user works with, procedures
that were hard to work out.

**Do not record:** anything derivable from the repo, secrets or credentials,
transient state ("지금 3번 파일 열려있음"), speculation, or content the user
flagged as private. When unsure whether something is durable, ask rather than
storing it.

`--kind pref` is injected into *every* session, so reserve it for things that
are always true. Over-using `pref` crowds out the prompt-matched recall.

## Read

    bin/hmem search "<query>" -n 10      # ad-hoc lookup
    bin/hmem recent -n 20                # what was learned lately
    bin/hmem stats                       # counts + most-recalled facts

## Correct

A stale fact is worse than a missing one, because it is injected with the same
confidence as a fresh one. When a recalled fact is contradicted:

    bin/hmem forget <id>
    bin/hmem add "<corrected fact>" --kind <kind> --tags <tags>

`add` and `forget` re-export `memory/facts.md` automatically. Commit that file —
it is the only copy that survives a new container.

## Rebuild

If `memory/hermes.db` is gone (fresh clone, wiped container), `bin/hboot` rebuilds
it on session start. To do it by hand: `bin/hmem import`.
