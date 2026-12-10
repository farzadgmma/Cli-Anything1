# FARZAD AI BRIDGE

**Local-first MCP control plane for Windows + Linux Production operations.**

این مخزن برای ساخت یک Bridge واقعی میان ChatGPT/Agent و سیستم Windows شما طراحی شده است. Bridge روی دستگاه شما اجرا می‌شود، اطلاعات SSH را محلی نگه می‌دارد و فقط ابزارهای مشخص‌شده را از طریق MCP منتشر می‌کند.

> **وضعیت نسخه:** 0.2.0 — اجرای محلی و ابزارهای محدود Read-only پیاده‌سازی شده‌اند. اتصال نهایی به ChatGPT از طریق OpenAI Secure MCP Tunnel، ثبت و نگهداری امن کلیدها، پنل تأیید انسانی، ابزارهای Write/Deploy و آزمون End-to-End هنوز Gateهای توسعه‌اند. این مخزن را با یک اتصال فعال به Production اشتباه نگیرید.

## شروع سریع

راهنمای کامل فارسی را از اینجا شروع کنید:

- [`docs/START-HERE-FA.md`](docs/START-HERE-FA.md) — نصب، تنظیمات، راه‌اندازی، اتصال و استفاده گام‌به‌گام.
- [`docs/GITHUB-PUBLIC-REPO-FA.md`](docs/GITHUB-PUBLIC-REPO-FA.md) — انتشار عمومی مخزن.
- [`docs/SECURE-MCP-TUNNEL-FA.md`](docs/SECURE-MCP-TUNNEL-FA.md) — اتصال خصوصی به ChatGPT از طریق OpenAI Secure MCP Tunnel.
- [`docs/CLI-ANYTHING-INTEGRATION-FA.md`](docs/CLI-ANYTHING-INTEGRATION-FA.md) — جایگاه CLI-Anything و روش ادغام.
- [`tasks/00-TASK-INDEX.md`](tasks/00-TASK-INDEX.md) — نقشه تسک‌ها و وابستگی‌ها.

## Design principles

- Deny-by-default and read-only by default.
- No general-purpose shell execution tool.
- No production write/deploy capability in this release.
- SSH keys, tunnel runtime keys and API credentials stay outside the repository.
- SSH host-key verification is mandatory.
- Bounded inputs, timeouts, output limits and audit metadata.
- Human approval must be implemented locally before write/deploy tools are introduced.

## Current tool inventory

- `bridge_health`
- `local_system_info`
- `local_git_status` (configured workspace roots only)
- `production_host_status` (disabled until configured)
- `production_docker_ps` (disabled until configured)
- `production_service_status` (exact service allowlist)
- `production_log_tail` (exact service allowlist, bounded)

## Quick start

PowerShell 7 is recommended; Windows PowerShell 5.1 may work for the setup scripts.

```powershell
# 1) Install dependencies and create a private config template
.\scripts\install.ps1

# 2) Configure private settings in:
notepad "$env:LOCALAPPDATA\FarzadAIBridge\bridge.toml"

# 3) Run tests
.\scripts\test.ps1

# 4) Start the stdio MCP server
.\scripts\run.ps1
```

Do not put actual credentials in `config/bridge.example.toml` or any tracked file.

## Public repository setup

This repository is intended to be public. The local publishing script creates `farzadgmma/Cli-Anything1` as a **public** repository using GitHub CLI after checking the authenticated GitHub owner and scanning files for common secret patterns:

```powershell
gh auth login
.\scripts\publish-public.ps1 -ConfirmPublic
```

Read [`docs/GITHUB-PUBLIC-REPO-FA.md`](docs/GITHUB-PUBLIC-REPO-FA.md) first. The publishing script deliberately aborts if a repository with that name already exists or if the GitHub account is not `farzadgmma`.

## Production connection

The known Production endpoint from the project context is `YOUR_PRODUCTION_HOST:YOUR_SSH_PORT`. Configure only the host, port, non-root SSH username, path to a private key, pinned `known_hosts` file and an exact service allowlist in the **private local config**. Never upload a private key or a tunnel runtime API key.

See [`docs/START-HERE-FA.md`](docs/START-HERE-FA.md) before enabling Production access.

## CLI-Anything

CLI-Anything is complementary: it helps generate Agent-native CLIs for specific software/codebases. FARZAD AI BRIDGE remains the security boundary, MCP interface, policy and approval layer. See [`docs/CLI-ANYTHING-INTEGRATION-FA.md`](docs/CLI-ANYTHING-INTEGRATION-FA.md).

## License

No open-source license has been selected yet. Public visibility does not itself grant permission to reuse, redistribute or modify the code. Choose a license before inviting outside contributions.