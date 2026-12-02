---
name: skill-name
description: >
  State what the skill does and when to apply it, in third person.
  Name the paired skill when the task crosses from HTTP implementation
  into REST design, or the reverse.
---

# Skill title

Copy this file to `skills/<skill-name>/SKILL.md` and replace every
placeholder. `name` must match that destination folder, use lowercase
letters, numbers, and hyphens, and stay within 64 characters. Do not use
`anthropic` or `claude` in `name`. The description must say what the
skill does and when to use it, in at most 1,024 characters.

Delete every author note, including this one, before submitting.

## 1. Skill name and scope

**Skill name:**

State the category this skill belongs to:

- **API Development** — HTTP implementation and contract correctness.
- **RESTful API Design** — resources, interactions, and REST constraints.

List the tasks that should trigger the skill. State the tasks that
belong to the other skill instead.

## 2. Purpose and when to use

State the engineering outcome. Say whether to use this skill before
implementation, during it, or at review. If both the contract's meaning
and its implementation are in play, tell the agent to load both skills.

## 3. Instructions for the AI agent

Write ordered steps the agent can follow. Required habits in this
repository:

1. Inspect the target repository and its public contract before editing.
2. Reuse the project's existing libraries and patterns.
3. Keep HTTP method semantics aligned with RFC 9110.
4. Use RFC 9457 Problem Details for HTTP API error bodies.
5. Separate authentication from authorization.
6. Do not claim full REST conformance unless the uniform interface,
   including hypermedia, is in scope. That judgement belongs to
   **RESTful API Design**.

Tell the agent to read `references/` only when a step needs a citation
or a worked example.

## 4. Best practices and standards

List only rules this skill owns. Put the RFC table in
`references/standards.md` and link it here. Record the date the
citations were checked.

`Idempotency-Key` is an IETF Internet-Draft, not a published RFC. Say so
if the skill mentions it.

## 5. Examples

Put worked examples in `references/examples.md` and link them here. Use
placeholder identifiers (`ord_123`, `cus_42`) and the host `example.com`.
No live credentials, tokens, or customer data.

## 6. Anti-patterns and corrections

| Anti-pattern | Why it is wrong | Better design |
| --- | --- | --- |
|  |  |  |

## 7. Validation checklist

- [ ] The change is in this skill's category, not the paired skill.
- [ ] Method, status, and cache behavior match the cited RFC.
- [ ] Errors that this skill governs use Problem Details.
- [ ] Authorization is not collapsed into authentication.
- [ ] Examples contain no secrets.
- [ ] REST conformance claims match the constraints the design actually meets.

## 8. Related skills and resources

- **API Development** — implementation, validation, Problem Details,
  authentication, authorization, versioning, pagination, caching,
  idempotency, security, OpenAPI, and testing.
- **RESTful API Design** — resources, URIs, uniform interface,
  statelessness, cacheability, layered system, and hypermedia.

Link `references/standards.md`, then add the currency note:

**Standards currency note:** References were checked on YYYY-MM-DD.
