---
name: skill-forge
description: Turn a procedure that was just worked out into a reusable skill file under .claude/skills/. Use after solving a multi-step task that took real effort to get right and is likely to recur, or when the user says to remember how something is done ("이 절차 저장해줘", "다음엔 이대로 해줘").
---

# Skill forge

Hermes Agent writes itself a skill after it solves something hard. Same idea:
capture the procedure while the details are still in context, so the next run
starts from the working version instead of rediscovering it.

## When to forge

Forge a skill when all three hold:

1. The procedure took more than one attempt, or encodes a non-obvious ordering,
   flag, or gotcha.
2. It will plausibly recur.
3. It is not already covered by an existing skill in `.claude/skills/`.

If only (1) and (3) hold, record a `--kind skill` fact with `bin/hmem` instead.
A skill file that never triggers is pure context tax on every session.

## How

Write `.claude/skills/<kebab-name>/SKILL.md`:

```markdown
---
name: <kebab-name>
description: <what it does> + <when to use it, in the words the user would actually type, Korean included>
---

# <Title>

## When this applies
<the trigger condition, concretely>

## Steps
1. <command or action, with the exact flags that worked>
2. ...

## Gotchas
- <the thing that failed on the first attempt, and why>
```

The `description` field is the only part read before the skill loads, so it
must carry the trigger. `description: 논문 관련 작업` triggers on nothing useful;
`description: KCI 국내 저널 투고용 원고를 저널별 양식에 맞춰 변환. "광고학연구 양식으로",
"투고 규정 맞춰줘" 요청 시 사용` triggers correctly.

## After forging

1. Record it: `bin/hmem add "<name> 스킬 추가: <한 줄 목적>" --kind skill --tags skills`
2. Tell the user the skill exists and what phrase triggers it. A skill they do
   not know about is a skill they will not use.
