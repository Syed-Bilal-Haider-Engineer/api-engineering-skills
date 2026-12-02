<p align="center">
  <img src="./assets/logo.png" alt="TU Chemnitz API Engineering Skills" width="480">
</p>

# API Engineering Skills

[![skills.sh](https://skills.sh/b/Syed-Bilal-Haider-Engineer/api-engineering-skills)](https://skills.sh/Syed-Bilal-Haider-Engineer/api-engineering-skills)

Two focused, portable Agent Skills for AI coding agents:

1. **API Development** — implementing reliable HTTP APIs.
2. **RESTful API Design** — modelling resources and applying REST architectural constraints.

The two skills are intentionally separate to avoid conflating "an API built with HTTP" with "an API that satisfies REST".

`skills/api-development/SKILL.md` is the implementation workflow: methods, status codes, validation, Problem Details, authentication, authorization, pagination, caching, idempotency, and OpenAPI. `skills/restful-api-design/SKILL.md` is the design workflow: resources, URIs, and the REST constraints. Standards tables and long examples live in each skill's `references/` directory and are read only when a task needs them.

## Package layout

Skill instructions are shared. Host-specific files only identify the plugin.

```text
api-engineering-skills/
├── plugin.json
├── .claude-plugin/
│   └── plugin.json
└── skills/
    ├── api-development/
    │   ├── SKILL.md
    │   └── references/
    └── restful-api-design/
        ├── SKILL.md
        └── references/
```

`plugin.json` is the portable [Agent Plugins](https://agent-plugins.org/specification) manifest. Cursor and OpenAI load it, then read `skills/`. Claude Code reads `.claude-plugin/plugin.json` for its own metadata and uses the same `skills/` directory.

## Install

Install with the [Skills CLI](https://github.com/vercel-labs/skills). Run the command from the project that should see the skills. That is project scope. Add `-g` to install the skills for every project on the machine.

The CLI keeps one canonical copy and links it into the agent directories. Do not also copy those skill folders by hand into `.cursor/skills`, `.agents/skills`, and `.claude/skills`. A second copy makes the agent load each skill twice.

List the skills without installing:

```bash
npx skills add Syed-Bilal-Haider-Engineer/api-engineering-skills --list
```

One skill, this project:

```bash
npx skills add Syed-Bilal-Haider-Engineer/api-engineering-skills --skill api-development
```

Both skills, this project:

```bash
npx skills add Syed-Bilal-Haider-Engineer/api-engineering-skills --skill api-development --skill restful-api-design
```

Both skills for Cursor, Claude Code, and Codex, this project:

```bash
npx skills add Syed-Bilal-Haider-Engineer/api-engineering-skills --skill api-development --skill restful-api-design -a cursor -a claude-code -a codex
```

Both skills for every project on this machine:

```bash
npx skills add Syed-Bilal-Haider-Engineer/api-engineering-skills -g -a cursor -a claude-code -a codex
```

`-a cursor` targets Cursor, `-a claude-code` targets Claude Code, and `-a codex` targets Codex. Omit `-a` to choose agents interactively.

Cursor and Codex can also load this repository as one Agent Plugin from the root `plugin.json`. Claude Code uses `.claude-plugin/plugin.json` and the same `skills/` directory. From a local checkout:

```bash
claude --plugin-dir /absolute/path/to/api-engineering-skills
```

## Usage

Load **API Development** alone when the resource model is already decided:

> Add POST /orders. Validate the body, return 201 with Location, and use Problem Details for validation errors. Do not redesign the resource model.

Load **RESTful API Design** alone when the task is the model, not the implementation:

> Design how a client cancels an order when cancellation can fail and must be auditable. Do not implement the service.

Load both when the task asks what the API should mean and how to build it.

## Which skill should the agent load?

| Task | Skill |
| --- | --- |
| Add an Express, Fastify, or FastAPI endpoint | API Development |
| Implement validation, status codes, headers, or Problem Details | API Development |
| Add authentication, authorization, caching, pagination, or idempotency | API Development |
| Create or update an OpenAPI contract | API Development |
| Decide whether `/orders/{id}` is the right resource model | RESTful API Design |
| Review REST constraints, statelessness, uniform interface, or HATEOAS | RESTful API Design |
| Design a workflow such as order cancellation or payment capture | RESTful API Design |
| Design and implement an API end to end | Load both |

## Tools the project may provide

Skills are instructions and reusable procedures; they do not install dependencies or grant tools by themselves. Give the agent access only to the tools already approved for the project.

Useful optional tools include:

- An OpenAPI validator/linter (for example, Redocly CLI or Spectral).
- The repository's existing test runner and HTTP integration-test tools.
- A schema validator already used by the project (for example, Zod, Ajv, or framework-native schemas).
- Contract/property-based testing tools where appropriate.
- Security scanning and dependency-audit tooling approved by the project.

Do not add all of these by default. The agent must inspect the repository and reuse its existing toolchain before proposing new dependencies.

## Engineering principles built into these skills

- Inspect the repository and its public contract before editing.
- Prefer standards and protocol semantics over framework folklore.
- Avoid breaking changes unless explicitly approved.
- Separate authentication from authorization.
- Check object-, property-, and function-level authorization.
- Treat retries, idempotency, concurrency, and caching as correctness concerns.
- Use RFC 9457 Problem Details for machine-readable HTTP errors.
- Do not claim full REST conformance when hypermedia or other constraints are absent.
- Keep OpenAPI, implementation, examples, and tests consistent.

## Contributing

Changes belong in the matching skill. Do not fold HTTP implementation rules into RESTful API Design, or REST constraints into API Development. Copy [templates/skill-template.md](./templates/skill-template.md) when adding a skill, and add an eval in [evals/evals.json](./evals/evals.json). The full rules are in [CONTRIBUTING.md](./CONTRIBUTING.md). Report unsafe skill guidance through [SECURITY.md](./SECURITY.md), not a public issue.

## Standards currency

The references were checked on **2026-12-02**. The skills cite the current published HTTP RFCs and OpenAPI Specification 3.2.1. The `Idempotency-Key` header document is identified as an active IETF Internet-Draft (draft-ietf-httpapi-idempotency-key-header-09), not a published RFC, as of that date.

## Project files

- [LICENSE](./LICENSE) — Apache License 2.0.
- [plugin.json](./plugin.json) — portable Agent Plugins manifest for Cursor and OpenAI.
- [.claude-plugin/plugin.json](./.claude-plugin/plugin.json) — Claude Code plugin metadata.
- [CONTRIBUTING.md](./CONTRIBUTING.md) — how to change a skill or add one under either category.
- [SECURITY.md](./SECURITY.md) — how to report skill guidance that would lead an agent to build an unsafe API.
- [templates/skill-template.md](./templates/skill-template.md) — starter copied to `skills/<skill-name>/SKILL.md`.
- [evals/evals.json](./evals/evals.json) — task prompts and expectations for both skills, in the skill-creator eval shape.

## Official skill-format references

- [Skills CLI](https://github.com/vercel-labs/skills)
- [Agent Plugins specification](https://agent-plugins.org/specification)
- [OpenAI — Build skills](https://learn.chatgpt.com/docs/build-skills)
- [Anthropic — Agent Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)
- [Agent Skills open standard](https://agentskills.io/)
