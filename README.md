# FARZAD AI BRIDGE

**Local-first MCP control plane for Windows and Linux Production operations.**

FARZAD AI BRIDGE is the planned secure bridge between ChatGPT/other agents, the owner's Windows workstation, and approved Linux Production systems. It keeps SSH private keys and service credentials on the owner's machine and exposes only explicitly registered, policy-checked tools through MCP.

## Project master specification

The complete Persian project contract is in the repository root:

**[PROJECT-REQUIREMENTS-AND-TARGET.md](./PROJECT-REQUIREMENTS-AND-TARGET.md)**

It defines the product goal, target architecture, transport boundaries, Windows and Production adapters, tool catalog, CLI-Anything integration, threat model, risk tiers, approval requirements, task roadmap FAB-001 through FAB-016, test strategy, release gates, and final Definition of Done.

## Target architecture

`ChatGPT / Agent → authenticated MCP session → FARZAD AI BRIDGE on Windows → Local adapters and/or restricted SSH adapter → Production`

For cloud-hosted ChatGPT, local stdio alone is not enough. The preferred path is the officially supported OpenAI Secure MCP Tunnel, after checking current platform, operating-system, and workspace eligibility. Do not expose SSH or an unauthenticated MCP listener to the public internet.

## Security invariants

- Deny by default; read-only access is the first operational milestone.
- No general-purpose agent-controlled shell tool.
- No SSH private key, password, API key, tunnel runtime key, database, production dump, or local audit log in this public repository.
- SSH host-key verification must remain enabled.
- Production write, restart, migration, delete, and deploy actions require a local human approval broker and separate owner authorization.
- GitHub push/merge does not imply Production deployment permission.
- All adapters need typed schemas, allowlists, timeouts, output limits, audit, and negative security tests.

## CLI-Anything

CLI-Anything is complementary, not the security or connectivity layer. It can help create Agent-native CLIs for specific applications and codebases. FARZAD AI BRIDGE remains responsible for MCP exposure, identity, authorization, policy, approval, secrets, and audit. See the master specification for integration constraints.

## Current repository contents and status

This repository currently contains:
- `PROJECT-REQUIREMENTS-AND-TARGET.md` — master product and engineering specification.
- `README.md` — project entry point and security contract.

The implementation starter package has been prepared separately as a local ZIP artifact. It is not yet checked into this repository as individual source files or a repository release asset. Do not infer that the source tree has been fully published, installed on Windows, connected to ChatGPT, or verified against Production.

## Intended delivery milestones

1. Local Windows installation and configuration.
2. MCP stdio server and typed Tool Registry.
3. Central Policy Engine, Secret Store, and structured audit.
4. Restricted local tools and Production SSH read-only adapter.
5. Secure ChatGPT connectivity through a supported Tunnel.
6. Local Approval UI, session/authentication, and job runtime.
7. Verified adapters for Docker, Nginx, SQLite, PM2/systemd, GitHub, Cloudflare, ArvanCloud, and CLI-Anything.
8. Controlled write/deploy workflows with preflight, SHA binding, backup, health checks, and rollback.
9. Windows, integration, security, staging, and release acceptance evidence.

## License

No open-source license has been selected. Public visibility alone does not grant reuse or redistribution rights.