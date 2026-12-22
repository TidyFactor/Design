# Skill Card — `tidyfactor-design`

## Description
`tidyfactor-design` — Code-native UI design lifecycle engine (Figma alternative) with Contextual Decision Layer (CDL) and pluggable CSS foundations.

This skill is **ready for commercial and non-commercial use**.

## Owner
**TidyFactor Engineering** — Maintained under [TidyFactor](https://github.com/TidyFactor) (`hello@tidyfactor.com`).

## License/Terms of Use
[Apache-2.0](LICENSE)

## Use Case
- **Primary users**: Developers and AI coding agents (Google Antigravity, Claude Code, Cursor, Codex, Windsurf).
- **Intended tasks**: See [SKILL.md](SKILL.md) command router for exact scoped workflows.
- **Out of scope / anti-triggers**: Tasks outside this skill's declared command table.

## Deployment Geography for Use
Global (8-language documentation: EN, AR, FA, ES, PT, ZH, DE, FR).

### Requirements / Dependencies
- **Requires API Key or External Credential**: `No`
- **Credential Type(s)**: `None`
- **Runtime / External Tools**: `Python 3.12+, Node.js 18+`
- **Network Access**: `None` during local execution.

Do not include secrets in prompts, logs, or output; use least-privilege credentials and rotate keys as appropriate.

## Known Risks and Mitigations
- **Risk & Mitigation**: Generated UI files write into the target project workspace; review tokens and accessibility contrast before shipping.
- **Risk**: `tools/build-skill.js` syncs packaged files to agent directories.
  **Mitigation**: Guarded by `fs.lstatSync(...).isSymbolicLink()` so active NTFS Junctions pointing to SSOT are never overwritten.

## References
- **Repository**: `https://github.com/TidyFactor/Design`
- **Release Tag**: `v1.10.0`
- **Security & Benchmark**: [BENCHMARK.md](BENCHMARK.md) (`SkillSpector v2.14.0 --no-llm`)
- **Baseline**: [`.skillspector-baseline.json`](.skillspector-baseline.json)
- **Detached Signature (OMS)**: `Pending` (trust anchor not yet provisioned; fail-open mode)

## Skill Output
- **Output type(s)**: Code, Markdown, YAML, JSON, or static/hypermedia web artifacts scoped to the user workspace.
- **Output format**: Standard project source formats (`SKILL.md` defines exact targets).
- **Side effects & limits**: Operates strictly inside the target project workspace; review diffs prior to merge/deploy.

## Skill Version
`v1.10.0` (synchronized with `package.json`, `.tidyfactor`, `brand.yaml`/`brand.json`, and `CHANGELOG.md`).

## Ethical Considerations
Human review is expected before deploying generated code, running destructive cleanup commands, or applying infrastructure/repository changes.
