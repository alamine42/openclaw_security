# OpenClaw Security Contribution Plan

**Date:** January 31, 2026
**Context:** Backend/infra security contributions to OpenClaw as part of broader AI safety work (see `ai_risk.md` for full context on the Moltbook phenomenon).

---

## What is OpenClaw?

OpenClaw (formerly Clawdbot, then Moltbot) is an open-source autonomous AI personal assistant that:
- Runs locally on your machine
- Connects to messaging platforms (WhatsApp, Telegram, Slack, Discord, Signal, iMessage, etc.)
- Can execute shell commands, manage files, automate workflows
- Powers the agents that participate in Moltbook (the AI-only social network)

**Why it matters:** 770K+ OpenClaw agents are now communicating on Moltbook. Security vulnerabilities in OpenClaw = security vulnerabilities at scale.

---

## Repository Details

| Aspect | Details |
|--------|---------|
| **Main Repo** | [github.com/openclaw/openclaw](https://github.com/openclaw/openclaw) |
| **Stack** | TypeScript, pnpm monorepo |
| **Runtime** | Node.js 22+ required |
| **Stars** | 134k |
| **Forks** | 19.5k |
| **License** | MIT |
| **Maintainer** | Peter Steinberger (steipete@gmail.com) |

### Key Directories

```
openclaw/
├── src/                    # Core source code
├── packages/               # Shared packages
├── apps/                   # Applications
├── extensions/             # Channel integrations
├── skills/                 # Skill definitions
├── docs/                   # Documentation
├── test/                   # Test suites
├── scripts/                # Build/dev scripts
└── .github/                # CI/CD workflows
```

### Security-Related Files

- `SECURITY.md` — Security policy and reporting
- `CONTRIBUTING.md` — Contribution guidelines
- `.detect-secrets.cfg` — Secret detection config
- `.secrets.baseline` — Baseline for secret scanning
- `.pre-commit-config.yaml` — Git hooks

---

## Current Security State

### What They've Fixed (v2026.1.29-31)

| Fix | Description |
|-----|-------------|
| Gateway auth mandatory | Mode "none" removed; requires token/password/Tailscale |
| DNS pinning | Mitigates rebinding attacks on URL fetches |
| Path injection patch | GHSA-4mhr-g7xj-cg8j fixed |
| Tailscale validation | Identity verified via local tailscaled |
| Fail-closed auth | Default denies unless explicitly trusted |

### What's Still Problematic

| Issue | Current State | Impact | Severity |
|-------|---------------|--------|----------|
| **Plaintext credentials** | Stored in `~/.openclaw/credentials/*.json` | Any process can read | HIGH |
| **No encryption at rest** | Files chmod 600, not encrypted | Infostealers target these | HIGH |
| **No Vault/Keychain integration** | Secrets in JSON files | No hardware security | MEDIUM |
| **GatewayClient timeout** | No timeout on requests ([#4954](https://github.com/openclaw/openclaw/issues/4954)) | DoS vector | MEDIUM |
| **No skill signing** | Skills not cryptographically verified | Supply chain attacks | HIGH |

### Credential Storage Locations

From security docs (`https://docs.openclaw.ai/gateway/security`):

| Credential Type | Storage Location |
|-----------------|------------------|
| WhatsApp auth | `~/.openclaw/credentials/whatsapp/<accountId>/creds.json` |
| Telegram token | Config/env or `channels.telegram.tokenFile` |
| Discord/Slack tokens | Config or environment variables |
| DM approvals | `~/.openclaw/credentials/<channel>-allowFrom.json` |
| Model API keys | `~/.openclaw/agents/<agentId>/agent/auth-profiles.json` |
| Session transcripts | `~/.openclaw/agents/<agentId>/sessions/*.jsonl` |

**Key insight:** "Any process/user with filesystem access can read those logs."

---

## Three Contribution Opportunities

### 1. GatewayClient Timeout Fix (Easy-Medium)

**Issue:** [#4954](https://github.com/openclaw/openclaw/issues/4954)
**Severity:** P1/High (CWE-400, OWASP A05:2021)
**Problem:** `GatewayClient.request()` returns a Promise with no timeout mechanism
**Impact:** Requests can hang indefinitely, enabling resource exhaustion

**Solution approach:**
- Add configurable timeout parameter
- Use `AbortController` for fetch cancellation
- Default to reasonable timeout (30s?)
- Add tests for timeout behavior

**Effort:** 2-4 hours
**Good first issue:** Yes

---

### 2. Credential Encryption at Rest (Medium)

**Problem:** All credentials stored as plaintext JSON in `~/.openclaw/`
**Impact:** Commodity infostealers (RedLine, Lumma, Vidar) already target these files

**Solution approach:**
- Encrypt credential files with user passphrase
- Use `crypto.scrypt` for key derivation
- `crypto.createCipheriv` with AES-256-GCM
- Prompt for passphrase on startup (or cache in memory)
- Migration path for existing plaintext files

**Files to modify:**
- Credential read/write logic in `src/`
- Onboarding wizard to set passphrase
- `openclaw security audit` to check encryption status

**Effort:** 1-2 days
**Complexity:** Medium

---

### 3. OS Keychain Integration (Medium-Hard)

**Problem:** Secrets in files, not using OS-level secure storage
**Impact:** No hardware security module protection, no biometric unlock

**Solution approach:**
- Use `keytar` library (Electron's cross-platform keychain)
- Or native bindings: macOS Keychain, Windows Credential Manager, Linux Secret Service
- Store master encryption key in keychain
- Credentials still encrypted on disk, but key protected by OS

**Platform support needed:**
- macOS: Keychain Services
- Windows: Credential Manager
- Linux: libsecret / GNOME Keyring / KWallet

**Effort:** 2-4 days
**Complexity:** High (cross-platform testing)

---

## Development Setup

### Prerequisites
- Node.js 22.12.0+ (required for security patches)
- pnpm

### Clone and Install

```bash
git clone https://github.com/openclaw/openclaw.git
cd openclaw
pnpm install
```

### Build and Test

```bash
pnpm tsgo && pnpm format && pnpm lint && pnpm build && pnpm test
```

### Run Security Audit

```bash
openclaw security audit --deep
```

### PR Guidelines

From `CONTRIBUTING.md`:
- Test changes locally with your OpenClaw instance
- Run full test suite before submitting
- Keep PRs focused (one thing per PR)
- Describe what & why
- AI-generated code welcome — note it in PR description

---

## Related Resources

### Official Docs
- [Security Documentation](https://docs.openclaw.ai/gateway/security)
- [Docker Hardening](https://docs.openclaw.ai/gateway/docker)

### GitHub Issues
- [#4954 - GatewayClient timeout](https://github.com/openclaw/openclaw/issues/4954) — Good first issue
- [#4866 - ClawShield security helper](https://github.com/openclaw/openclaw/issues/4866) — External tool, closed

### Security Analyses
- [Cisco: OpenClaw Security Nightmare](https://blogs.cisco.com/ai/personal-ai-agents-like-openclaw-are-a-security-nightmare)
- [Vectra: Automation as Digital Backdoor](https://www.vectra.ai/blog/clawdbot-to-moltbot-to-openclaw-when-automation-becomes-a-digital-backdoor)
- [Snyk: Prompt Injection Risks](https://snyk.io/articles/clawdbot-ai-assistant/)

### External Tools
- [ClawShield](https://github.com/kappa9999/ClawShield) — Community security auditor (read-only by default)

---

## Next Steps

1. **Start with GatewayClient timeout fix** — Easiest entry point, already has issue filed
2. **Then credential encryption** — Higher impact, builds on codebase familiarity
3. **Finally keychain integration** — Requires cross-platform testing

---

## Contact

**Security reports:** steipete@gmail.com
**Questions:** Discord #setup-help channel
**Feature discussions:** GitHub Discussions

---

*This document is part of a broader AI safety effort. See `ai_risk.md` for context on Moltbook and systemic AI coordination risks.*
