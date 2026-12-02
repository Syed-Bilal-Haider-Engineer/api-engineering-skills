#  API Engineering Skills

Two focused, portable Agent Skills for AI coding agents:

1.  **API Development** --- implementing reliable HTTP APIs.
2.  **RESTful API Design** --- modelling resources and applying REST
    architectural constraints.

The two skills are intentionally separate to avoid conflating "an API
built with HTTP" with "an API that satisfies REST".

## Package layout

Skill instructions are shared. Host-specific files only identify the
plugin.

``` text
api-engineering-skills/
├── plugin.json
├── .claude-plugin/
│   └── plugin.json
└── skills/
    ├── api-development/SKILL.md
    └── restful-api-design/SKILL.md
```

`plugin.json` is the portable [Agent Plugins](https://agent-plugins.org/specification)
manifest. Cursor and OpenAI load it, then read `skills/`. Claude Code
reads `.claude-plugin/plugin.json` for its own metadata and uses the
same `skills/` directory.

Each skill uses the standard `SKILL.md` filename and frontmatter with a
`name` and a task-specific `description`.

## Install

Install this repository as one plugin. Do not also copy `skills/` into
`.cursor/skills`, `.agents/skills`, or `.claude/skills` in the same
project. Those locations are scanned separately, and the agent would
load each skill twice.

### Cursor and OpenAI

Both hosts use the root `plugin.json`. In Cursor, install the plugin
from Customize, or develop it from `~/.cursor/plugins/local`. OpenAI
Codex and ChatGPT accept the same portable manifest and discover skills
from `skills/`.

### Claude Code

Claude Code uses `.claude-plugin/plugin.json` for the plugin name,
version, description, and author. Skills stay in `skills/`. Load the
repository with `--plugin-dir`, or add it to a Claude Code marketplace.

## Which skill should the agent load?

  -----------------------------------------------------------------------
  Task                                Skill
  ----------------------------------- -----------------------------------
  Add an Express/Fastify/FastAPI      API Development
  endpoint                            

  Implement validation, status codes, API Development
  headers, or Problem Details         

  Add authentication, authorization,  API Development
  caching, pagination, or idempotency 

  Create or update an OpenAPI         API Development
  contract                            

  Decide whether `/orders/{id}` is    RESTful API Design
  the right resource model            

  Review REST constraints,            RESTful API Design
  statelessness, uniform interface,   
  or HATEOAS                          

  Design a workflow such as order     RESTful API Design
  cancellation or payment capture     

  Design and implement an API         Load both
  end-to-end                          
  -----------------------------------------------------------------------

## Tools the project may provide

Skills are instructions and reusable procedures; they do not install
dependencies or grant tools by themselves. Give the agent access only to
the tools already approved for the project.

Useful optional tools include:

-   An OpenAPI validator/linter (for example, Redocly CLI or Spectral).
-   The repository's existing test runner and HTTP integration-test
    tools.
-   A schema validator already used by the project (for example, Zod,
    Ajv, or framework-native schemas).
-   Contract/property-based testing tools where appropriate.
-   Security scanning and dependency-audit tooling approved by the
    project.

Do not add all of these by default. The agent must inspect the
repository and reuse its existing toolchain before proposing new
dependencies.

## Engineering principles built into these skills

-   Inspect the repository and its public contract before editing.
-   Prefer standards and protocol semantics over framework folklore.
-   Avoid breaking changes unless explicitly approved.
-   Separate authentication from authorization.
-   Check object-, property-, and function-level authorization.
-   Treat retries, idempotency, concurrency, and caching as correctness
    concerns.
-   Use RFC 9457 Problem Details for machine-readable HTTP errors.
-   Do not claim full REST conformance when hypermedia or other
    constraints are absent.
-   Keep OpenAPI, implementation, examples, and tests consistent.

## Standards currency

The references were checked on **2026-12-02**. The skills cite the
current published HTTP RFCs and OpenAPI Specification 3.2.1. The
`Idempotency-Key` header document is identified as an active IETF
Internet-Draft (draft-ietf-httpapi-idempotency-key-header-09), not a
published RFC, as of that date.

## Project files

-   [LICENSE](./LICENSE) --- Apache License 2.0.
-   [plugin.json](./plugin.json) --- portable Agent Plugins manifest for
    Cursor and OpenAI.
-   [.claude-plugin/plugin.json](./.claude-plugin/plugin.json) --- Claude
    Code plugin metadata.
-   [CONTRIBUTING.md](./CONTRIBUTING.md) --- how to change a skill or add
    one under either category.
-   [SECURITY.md](./SECURITY.md) --- how to report skill guidance that
    would lead an agent to build an unsafe API.
-   [templates/SKILL.md](./templates/SKILL.md) --- starter with Claude
    Agent Skills frontmatter and this repository's section order.
-   [evals/evals.json](./evals/evals.json) --- task prompts and
    expectations for both skills, in the skill-creator eval shape.

## Official skill-format references

-   [Cursor --- Agent Skills](https://cursor.com/docs/skills)
-   [OpenAI --- Build skills / Codex skill
    locations](https://learn.chatgpt.com/docs/build-skills)
-   [Anthropic --- Agent Skills
    overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)
-   [Agent Skills open standard](https://agentskills.io/)
