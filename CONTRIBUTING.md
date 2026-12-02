# Contributing

This repository holds portable Agent Skills for API engineering. Skills
are instruction files an agent loads when a task matches their
description. They follow the [Agent Skills](https://agentskills.io/)
layout used by Claude: a folder with a `SKILL.md` file, YAML frontmatter,
and a markdown body.

The repository has two categories, and they stay separate:

| Category | Folder | Use it for |
| --- | --- | --- |
| API Development | `skills/api-development/` | Implementing, reviewing, testing, and documenting HTTP APIs |
| RESTful API Design | `skills/restful-api-design/` | Resource modelling, URI design, and REST architectural constraints |

An HTTP API is not automatically RESTful. Do not merge the two skills,
and do not move implementation rules (validation, Problem Details,
authentication, OpenAPI) into the design skill, or architectural rules
(uniform interface, statelessness, hypermedia) into the development skill.
When a task needs both, the descriptions should tell the agent to load
both.

## What to contribute

- Corrections to HTTP semantics, status codes, headers, or security guidance.
- Clearer REST constraint language, with an honest conformance boundary.
- Examples and anti-patterns that match the skill they sit in.
- A new skill under one of the two categories, when the existing skill
  would become unfocused if the material were added to it.
- Eval prompts in `evals/evals.json` that fail when the skill is ignored.

Out of scope: framework tutorials, a specific company's API, agent
configuration for Cursor, Claude, or Codex, and scripts that are not
required to apply the skill.

## Skill layout

Copy `templates/skill-template.md` to `skills/<skill-name>/SKILL.md`.
`name` must match the folder name. The template is not named `SKILL.md`
on purpose, so agents do not load it as a skill.

```text
skills/<skill-name>/
├── SKILL.md
└── references/
    ├── standards.md
    └── examples.md
```

Keep `SKILL.md` in this order:

1. Skill name and scope
2. Purpose and when to use
3. Instructions for the AI agent
4. Best practices and standards
5. Examples
6. Anti-patterns and corrections
7. Validation checklist
8. Related skills and resources

Put RFC tables and long examples in `references/`, and link them from
the workflow. `SKILL.md` should stay the procedure and the checklist.
Link the canonical specification instead of pasting it.

## Frontmatter

Claude loads `name` and `description` on every turn and uses the
description to decide whether to read the rest of the file. Both fields
are required.

```yaml
---
name: skill-name
description: >
  What the skill does and when to use it, including the kind of user
  request that should trigger it. Name the paired skill when the task
  crosses from HTTP implementation into REST design, or the reverse.
---
```

Constraints from the Claude Agent Skills format:

- `name` is at most 64 characters and uses only lowercase letters,
  numbers, and hyphens.
- `name` must not contain `anthropic` or `claude`.
- `description` is non-empty, at most 1,024 characters, and states both
  what the skill does and when to use it.
- Neither field contains XML tags.

Write the description in third person. Say when to use the other skill
in this repository. Do not describe an implementation skill as proof of
REST conformance.

## Standards

Prefer the published specification over framework habit.

- HTTP semantics: RFC 9110. HTTP caching: RFC 9111.
- HTTP API errors: RFC 9457 Problem Details.
- REST: Fielding's dissertation, Chapter 5. Do not treat the Richardson
  Maturity Model as the definition of REST.
- Resource updates: RFC 6902 JSON Patch and RFC 7396 JSON Merge Patch.
- Links: RFC 8288.
- API description: OpenAPI Specification 3.2.1, when the target project
  already uses OpenAPI.
- API security guidance should stay consistent with the OWASP API
  Security Top 10 and with the checks already in API Development:
  authentication is not authorization, and object-, property-, and
  function-level checks are separate.

Record the date you checked a citation. The current skills were checked
on 2026-12-02. The `Idempotency-Key` header is an IETF Internet-Draft
(`draft-ietf-httpapi-idempotency-key-header-09`), not a published RFC.
Do not promote a draft to a normative requirement.

## Evals

`evals/evals.json` holds the task prompts used to check both skills. The
shape follows the [skill-creator eval schema](https://github.com/anthropics/skills/blob/main/skills/skill-creator/references/schemas.md):
each skill has a `skill_name` and an `evals` array. Because this
repository has two skills, those objects live under `skills`.

When you change a rule, add or update an eval whose expectations fail if
an agent ignores that rule. Expectations must be checkable from the
agent's result. Do not assert tone, and do not require a particular
framework.

Each eval has:

- `id` — unique integer within that skill
- `prompt` — a realistic user task
- `expected_output` — what a correct result does
- `files` — optional input paths; use `[]` when the prompt needs none
- `expectations` — verifiable statements

## Review checklist

- The change is in the right skill.
- The description still says what the skill does and when to load it.
- Method semantics, status codes, and cache behavior match the cited RFC.
- The text does not call a JSON HTTP API fully RESTful unless the uniform
  interface, including hypermedia, is actually required.
- Examples use placeholder hosts, identifiers, and credentials.
- Error guidance uses Problem Details where it describes an HTTP API error.
- A standards claim was re-checked, and the currency date is updated when
  the claim changed.
- `evals/evals.json` covers the changed rule.
- `templates/skill-template.md` still matches the section order if that order changed.

## License

By submitting a contribution you agree it is licensed under the
Apache License 2.0. See [LICENSE](./LICENSE).

## Security

Do not open a public issue for guidance that would cause credential
leakage, authentication bypass, or another vulnerability. See
[SECURITY.md](./SECURITY.md).
