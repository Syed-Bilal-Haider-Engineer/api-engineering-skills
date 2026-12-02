# Security Policy

This repository publishes Agent Skills: instructions an agent follows
while designing or implementing HTTP APIs. A flawed instruction can send
that agent toward an insecure API. The security boundary here is the
skill content, not a deployed service.

The skills are trusted only after review. Claude's Agent Skills guidance
treats a skill like installed software: read every bundled file, and
reject instructions that do not match the skill's stated purpose. These
skills are instruction-only. They must not fetch remote content, hide
tool use, or direct an agent to move data off the machine.

## Reporting a vulnerability

Report skill content that would cause an agent to:

- skip authentication, or treat authentication as authorization
- skip object-, property-, function-, or tenant-level authorization
- put secrets, tokens, or personal data in URLs, logs, error bodies, or
  examples that look copy-pasteable
- perform a state change on `GET` or `HEAD`
- cache a private or authenticated representation in a shared cache
- disable TLS, validation, rate limits, or credential checks
- accept an unbounded body, upload, or query
- call the result fully RESTful while omitting a control the skill itself
  treats as a security-relevant constraint, such as self-descriptive
  messages or explicit cache metadata

Use one of these private channels:

- [GitHub private vulnerability reporting](https://github.com/Syed-Bilal-Haider-Engineer/api-engineering-skills/security/advisories/new)
- Email [bilaldev151214@gmail.com](mailto:bilaldev151214@gmail.com)

Do not file a public issue, pull request, or discussion for an unfixed
security problem in the skills.

Include:

- the file and heading
- the unsafe instruction, quoted
- the API behavior an agent would produce by following it
- the specification or project rule it contradicts, when you know it

## Response

You will get an acknowledgement within 7 days. A confirmed issue is
fixed in the skill text and, when the rule is testable, covered by an
expectation in `evals/evals.json`. The standards-currency date in the
affected skill is updated when the correction depends on a specification.

## Out of scope

- Vulnerabilities in a service that merely used these skills.
- The Claude API, Claude Code, Cursor, Codex, or another agent host.
- Vulnerabilities in third-party specifications, frameworks, or OpenAPI
  tools linked from the skills.
- General REST style disagreements that do not create an unsafe HTTP
  behavior. Open those as a normal issue.

## Rules for examples and new skills

Examples use placeholder values such as `ord_123`, `example.com`, and
`***`. They do not contain live credentials, customer data, or internal
hostnames. A new skill under either category follows the same rules and
[CONTRIBUTING.md](./CONTRIBUTING.md).
