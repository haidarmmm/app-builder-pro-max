# App Builder Pro Max

A reusable AI coding-agent skill for modern, secure, responsive application development, testing, troubleshooting and optimization.

## What it does
- Establishes a verifiable baseline before modifying existing software.
- Guides architecture, error handling, responsiveness and bilingual Arabic/English UI.
- Requires risk-based security checks and repeatable verification.
- Measures performance with comparable workloads rather than making unsupported latency claims.
- Encourages self-contained demos, repeatable builds and practical handoff.

## Files
- [SKILL.md](SKILL.md) — core agent instructions
- [agents/openai.yaml](agents/openai.yaml) — agent interface metadata
- [assets/icon.svg](assets/icon.svg) — skill icon

## Usage
Use the skill with a coding assistant that supports SKILL.md-based skills. Copy the repository's skill files into the assistant's supported skill directory, or provide SKILL.md as explicit development instructions if skill installation is unavailable. Installation steps depend on the host.

Example prompts:
- Use App Builder Pro Max to build an Android demo that runs without manually configuring an API endpoint.
- Use App Builder Pro Max to investigate slow API responses, preserve access controls and compare p95 latency before and after the change.
- Use App Builder Pro Max to add saved searches to an Arabic/English mobile application.

The skill provides a workflow; it is not a standalone app or a guarantee of security, performance or compliance. The coding agent must still have appropriate tools and access to perform and verify the work.

## License
[MIT](LICENSE)

Created by Haidar Merhej. [Engineering portfolio](https://github.com/haidarmmm/portfolio)
