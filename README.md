# Engineering Field Notes

Practical, verified troubleshooting notes and technical solutions from real-world engineering work.

This repository is a searchable collection of problems investigated, root causes identified, fixes applied, and results verified. Entries prioritize reproducible evidence over speculation.

## Troubleshooting notes

### Windows
- [Windows Codex Sandbox: Diagnosing `helper_unknown_error` and ACL Provisioning Failures](windows/codex-sandbox-acl-helper-unknown-error.md)

## Repository structure

- `windows/` — Windows, PowerShell, permissions, drivers, and desktop tooling
- `development-tools/` — IDEs, CLIs, build systems, and developer workflows
- `git/` — Git, GitHub, and repository workflows
- `ai-and-llm/` — AI tooling, local inference, and LLM integrations
- `networking/` — Network configuration and connectivity
- `hardware/` — Hardware, firmware, and device troubleshooting
- `infrastructure/` — Services, containers, deployment, and infrastructure

## Entry format

Each note should document:

1. **Problem** — observable symptoms and error messages
2. **Root cause** — cause supported by evidence
3. **Investigation** — checks that isolated the cause
4. **Solution** — exact change and its scope
5. **Verification** — commands, logs, and observed results
6. **Limitations** — unresolved warnings, assumptions, and environment-specific details

Only publish information that is safe to share. Remove personal identifiers, machine-specific paths, secrets, tokens, and private logs. Clearly label unverified steps and environment-specific findings.
