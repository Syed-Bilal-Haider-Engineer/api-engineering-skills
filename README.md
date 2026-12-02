#  API Engineering Skills

Two focused, portable Agent Skills for AI coding agents:

1.  **API Development** --- implementing reliable HTTP APIs.
2.  **RESTful API Design** --- modelling resources and applying REST
    architectural constraints.

The two skills are intentionally separate to avoid conflating "an API
built with HTTP" with "an API that satisfies REST".

## Package layout

This archive contains equivalent copies for three agent environments:

``` text
cursor/
  .cursor/skills/
    api-development/SKILL.md
    restful-api-design/SKILL.md

codex/
  .agents/skills/
    api-development/SKILL.md
    restful-api-design/SKILL.md

claude/
  .claude/skills/
    api-development/SKILL.md
    restful-api-design/SKILL.md
```

Each skill uses the standard `SKILL.md` filename and frontmatter with a
`name` and a task-specific `description`.

## Install

Choose **one** target environment and copy that directory's hidden
folder into your project root.

### Cursor

Copy `cursor/.cursor/` into the repository root:

``` text
your-project/
  .cursor/
    skills/
      api-development/SKILL.md
      restful-api-design/SKILL.md
```

### OpenAI Codex

Copy `codex/.agents/` into the repository root:

``` text
your-project/
  .agents/
    skills/
      api-development/SKILL.md
      restful-api-design/SKILL.md
```

### Claude Code

Copy `claude/.claude/` into the repository root:

``` text
your-project/
  .claude/
    skills/
      api-development/SKILL.md
      restful-api-design/SKILL.md
```

**Important:** Cursor supports multiple compatible skill directories,
including `.cursor/skills`, `.agents/skills`, `.claude/skills`, and
`.codex/skills`. Do not copy all three variants into the same repository
unless you intentionally want duplicate skill discovery. Choose one
directory for the agent you are using.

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

-   [LICENSE](./LICENSE) --- Apache License 2.0, the license used for
    the open-source skills in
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
