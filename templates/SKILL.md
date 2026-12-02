---
name: template-skill
description: >
  Starter for a new skill in this repository. Use only while authoring
  or revising a skill, not while implementing an endpoint or designing
  resources. Copy it to skills/<skill-name>/SKILL.md. Use API Development
  for HTTP implementation, validation, errors, security, and OpenAPI.
  Use RESTful API Design for resource modelling and REST constraints.
---

# Skill title

Replace this template. Do not load it for an API task. `name` must match
the destination folder, use lowercase letters, numbers, and hyphens, and
stay within 64 characters. Do not use `anthropic` or `claude` in `name`.
The description must say what the skill does and when to use it, in at
most 1,024 characters, and must name the paired skill when the task
crosses the HTTP-versus-REST boundary.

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

## 4. Best practices and standards

List only rules this skill owns. Cite the specification, not a framework
default. Record the date the citations were checked.

Standards already used by this repository:

| Topic | Reference |
| --- | --- |
| HTTP semantics | RFC 9110 |
| HTTP caching | RFC 9111 |
| Problem Details | RFC 9457 |
| REST constraints | Fielding, Chapter 5 |
| JSON Patch / JSON Merge Patch | RFC 6902 / RFC 7396 |
| Web Linking | RFC 8288 |
| OpenAPI | Specification 3.2.1 |
| API security | OWASP API Security Top 10 |

`Idempotency-Key` is an IETF Internet-Draft, not a published RFC. Say so
if the skill mentions it.

## 5. Examples

Give one correct example and, where useful, a weaker alternative. Use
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

Link the specifications this skill cites, then add the currency note:

**Standards currency note:** References were checked on YYYY-MM-DD.
