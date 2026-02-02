# OpenClaw Security Hardening - Implementation Plan v2

**Version:** 2.0 (Revised after review)
**Date:** January 31, 2026
**Project:** Security contributions to OpenClaw (github.com/openclaw/openclaw)
**Goal:** Address the top 5 security vulnerabilities in OpenClaw through upstream contributions

---

## Executive Summary

This plan addresses five critical security gaps in OpenClaw, an autonomous AI assistant platform powering 770K+ agents. The work is structured into 5 sprints, prioritizing critical vulnerabilities first. Each task is atomic and produces a single, focused PR for easier upstream acceptance.

### Security Gaps (Priority Order)

| Priority | Gap | Severity | Sprint |
|----------|-----|----------|--------|
| 1 | Missing request timeouts (DoS) | MEDIUM | Sprint 1 |
| 2 | Plaintext credential storage | HIGH | Sprint 2 |
| 3 | Plaintext session transcripts | HIGH | Sprint 2 |
| 4 | Unsigned skill loading | HIGH | Sprint 3 |
| 5 | Weak prompt injection protection | HIGH | Sprint 4 |

### Contribution Strategy

**Before coding:**
1. Open issue: "Security Improvements Proposal" with summary
2. Get maintainer buy-in on approach
3. Submit atomic PRs (one logical change per PR)

---

## Sprint 0: Setup & Reconnaissance

**Goal:** Establish development environment, understand codebase, engage maintainers.

**Deliverable:** Development environment ready; maintainer discussion opened.

---

### Epic 0.1: Environment Setup

**Success Criteria:**
- OpenClaw builds and tests pass locally
- Codebase structure documented
- Security audit baseline captured

#### Task 0.1.1: Clone and Verify Build
**Description:** Clone OpenClaw repository, install dependencies, verify build succeeds.
**Validation:** `pnpm build` exits with code 0
**Effort:** Small

#### Task 0.1.2: Run Test Suite
**Description:** Execute full test suite, document any failures, understand test conventions.
**Validation:** Test suite runs; pass/fail counts documented
**Effort:** Small

#### Task 0.1.3: Run Security Audit Baseline
**Description:** Run `openclaw security audit --deep`, document current state as baseline.
**Validation:** Audit completes; baseline report saved
**Effort:** Small

#### Task 0.1.4: Map Credential Handling Code
**Description:** Identify all credential read/write locations in codebase. Document file paths, functions, and data flow.
**Validation:** Code map document with file:line references for all credential operations
**Effort:** Medium

#### Task 0.1.5: Map Session Storage Code
**Description:** Identify session log read/write locations, understand JSONL format and access patterns.
**Validation:** Code map document with file:line references for session operations
**Effort:** Small

#### Task 0.1.6: Map GatewayClient Implementation
**Description:** Analyze GatewayClient request methods, identify timeout gaps, document current error handling.
**Validation:** Analysis document with all request methods catalogued
**Effort:** Small

---

### Epic 0.2: Maintainer Engagement

**Success Criteria:**
- Issue opened in OpenClaw repository
- Maintainer response received
- Approach approved or refined

#### Task 0.2.1: Draft Security Proposal Issue
**Description:** Write GitHub issue summarizing security findings and proposed fixes. Include severity ratings, proposed approach, and request for feedback.
**Validation:** Issue draft reviewed internally
**Effort:** Small

#### Task 0.2.2: Submit Issue and Await Response
**Description:** Open issue in openclaw/openclaw repository, monitor for maintainer response.
**Validation:** Issue opened; maintainer engagement received
**Effort:** Small (waiting time variable)

---

## Sprint 1: Quick Win - Request Timeout Fix

**Goal:** Fix GatewayClient timeout vulnerability (Issue #4954).

**Deliverable:** PR submitted with configurable timeouts, AbortController integration, tests.

---

### Epic 1.1: GatewayClient Timeout Fix

**Success Criteria:**
- All GatewayClient requests have configurable timeout
- Default timeout of 30 seconds
- AbortController used for clean cancellation
- 100% test coverage for timeout behavior
- PR submitted

#### Task 1.1.1: Implement AbortController Timeout Wrapper
**Description:** Add timeout parameter to GatewayClient constructor. Create AbortController wrapper for all fetch/WebSocket requests. Set default timeout to 30000ms.
**Validation:** Code compiles; existing tests pass
**Effort:** Medium

#### Task 1.1.2: Create TimeoutError Class
**Description:** Create TimeoutError class extending Error. Add timeout-specific error messages. Ensure clean resource cleanup on timeout.
**Validation:** TimeoutError thrown after configured duration
**Effort:** Small

#### Task 1.1.3: Add Timeout Configuration
**Description:** Add timeout configuration to gateway config schema. Support environment variable override. Document configuration options.
**Validation:** Config values respected; env var works
**Effort:** Small

#### Task 1.1.4: Write Timeout Unit Tests
**Description:** Write unit tests: request times out after configured duration, AbortController cancels properly, resources cleaned up, custom timeout values work, timeout of 0 means no timeout.
**Validation:** All tests pass; >80% coverage on new code
**Effort:** Medium

#### Task 1.1.5: Write Timeout Integration Tests
**Description:** Test timeout with actual HTTP requests, WebSocket connections, and retry logic integration.
**Validation:** Integration tests pass
**Effort:** Small

#### Task 1.1.6: Prepare Timeout PR
**Description:** Run full test suite, linter, formatter. Write PR description referencing issue #4954. Submit PR.
**Validation:** PR submitted; CI passes
**Effort:** Small

---

## Sprint 2: Credential & Session Encryption

**Goal:** Encrypt all credentials and session logs at rest.

**Deliverable:** Two PRs - one for crypto infrastructure + credential encryption, one for session encryption.

---

### Epic 2.1: Encryption Infrastructure

**Success Criteria:**
- Crypto module with AES-256-GCM encryption/decryption
- Key derivation using crypto.scrypt
- Secure random IV generation
- 100% test coverage

#### Task 2.1.1: Design Encryption API
**Description:** Define encrypt/decrypt interface. Design key derivation parameters (N=2^16, r=8, p=1). Design IV handling (random 12 bytes). Document security properties.
**Validation:** API design document created
**Effort:** Small

#### Task 2.1.2: Implement Key Derivation
**Description:** Implement crypto.scrypt key derivation. Generate random 32-byte salt. Include salt in encrypted output. Add optional in-memory key caching.
**Validation:** Unit tests pass for key derivation
**Effort:** Medium

#### Task 2.1.3: Implement AES-256-GCM Encryption
**Description:** Create encrypt function using crypto.createCipheriv. Generate random 12-byte IV. Handle authentication tag. Return: salt || IV || authTag || ciphertext.
**Validation:** Encrypt/decrypt roundtrip test passes
**Effort:** Medium

#### Task 2.1.4: Implement Decryption with Error Handling
**Description:** Create decrypt function. Verify authentication tag. Handle wrong passphrase gracefully with clear error message. Handle corrupted data.
**Validation:** Wrong passphrase returns clear error; corrupted data detected
**Effort:** Small

#### Task 2.1.5: Write Comprehensive Crypto Tests
**Description:** Test: different output each time (random IV), roundtrip recovery, wrong passphrase fails, tampered ciphertext fails auth, empty data works, large data (>1MB) works, binary data works.
**Validation:** All tests pass; 100% coverage on crypto module
**Effort:** Medium

---

### Epic 2.2: Credential File Encryption

**Success Criteria:**
- All credential files encrypted at rest
- Passphrase prompt on startup
- Migration tool for existing credentials
- Feature flag to disable if issues arise

#### Task 2.2.1: Create CredentialStore Abstraction
**Description:** Create CredentialStore interface abstracting read/write operations. Support format detection (encrypted vs plaintext). Include version metadata for future upgrades.
**Validation:** Interface defined; compiles
**Effort:** Small

#### Task 2.2.2: Implement Encrypted Credential Storage
**Description:** Implement CredentialStore with encryption. Detect format on read. Encrypt on write. Set file permissions to 600.
**Validation:** Can save and load encrypted credentials
**Effort:** Medium

#### Task 2.2.3: Add Passphrase Prompt
**Description:** Detect encrypted credentials on startup. Prompt for passphrase via TTY. Validate by attempting decryption. Cache derived key in memory. Support OPENCLAW_PASSPHRASE env var.
**Validation:** Manual test of startup flow works
**Effort:** Medium

#### Task 2.2.4: Create Migration Tool
**Description:** Create `openclaw credentials migrate` command. Detect plaintext files. Prompt for new passphrase. Backup original files. Encrypt all credentials. Delete plaintext after success.
**Validation:** Migration converts test credentials successfully
**Effort:** Medium

#### Task 2.2.5: Add Encryption CLI Commands
**Description:** Add `openclaw credentials status` (show encryption state). Add `openclaw credentials change-passphrase`. Integrate with `openclaw security audit`.
**Validation:** Commands work as expected
**Effort:** Small

#### Task 2.2.6: Add Feature Flag
**Description:** Add `security.credentialEncryption: true/false` config option. Default to true. Allow disable for troubleshooting. Log warning when disabled.
**Validation:** Feature flag toggles behavior
**Effort:** Small

#### Task 2.2.7: Write Credential Encryption Tests
**Description:** Test: startup with encrypted credentials, migration from plaintext, wrong passphrase handling, backup and rollback, multiple credential files, feature flag behavior.
**Validation:** All tests pass
**Effort:** Medium

#### Task 2.2.8: Prepare Credential Encryption PR
**Description:** Run test suite, update CHANGELOG, write PR description with security context and migration instructions.
**Validation:** PR submitted; CI passes
**Effort:** Small

---

### Epic 2.3: Session Transcript Encryption

**Success Criteria:**
- Session logs encrypted at rest
- Same passphrase as credentials
- Streaming-friendly per-entry encryption
- Performance overhead <10%

#### Task 2.3.1: Design Streaming Encryption Format
**Description:** Design format for encrypted JSONL where each line can be decrypted independently. Include entry index for ordering. Document format.
**Validation:** Format design document created
**Effort:** Small

#### Task 2.3.2: Implement Encrypted Session Writer
**Description:** Create writer that encrypts each JSONL entry separately. Use same passphrase/key as credentials. Maintain stream compatibility.
**Validation:** Can write encrypted session entries
**Effort:** Medium

#### Task 2.3.3: Implement Encrypted Session Reader
**Description:** Create reader supporting streaming reads. Handle partial/corrupted files gracefully. Detect encryption format vs plaintext.
**Validation:** Can read encrypted session files
**Effort:** Medium

#### Task 2.3.4: Add Session Migration
**Description:** Extend migration tool to handle session files. Support selective migration by agent or date range. Handle large session files efficiently.
**Validation:** Migration of test sessions works
**Effort:** Medium

#### Task 2.3.5: Performance Benchmarking
**Description:** Benchmark encryption overhead on session write/read. Test with files up to 100MB. Optimize if overhead exceeds 10%.
**Validation:** Performance within acceptable bounds
**Effort:** Small

#### Task 2.3.6: Write Session Encryption Tests
**Description:** Test: write and read encrypted sessions, large session handling, concurrent access, corruption detection, format detection.
**Validation:** All tests pass
**Effort:** Medium

#### Task 2.3.7: Prepare Session Encryption PR
**Description:** Run test suite, update docs, write PR description.
**Validation:** PR submitted; CI passes
**Effort:** Small

---

## Sprint 3: Skill Signing & Verification

**Goal:** Implement cryptographic signing for skills.

**Deliverable:** Two PRs - one for signing infrastructure, one for verification integration.

---

### Epic 3.1: Skill Signing Infrastructure

**Success Criteria:**
- Ed25519 key generation
- Skill manifest signing
- Signature embedded in skill package

#### Task 3.1.1: Design Signing Protocol
**Description:** Document signing algorithm (Ed25519), what gets signed (manifest + content hash), signature format, key distribution approach.
**Validation:** Design document reviewed
**Effort:** Small

#### Task 3.1.2: Implement Key Generation
**Description:** Create `openclaw skills keygen` command. Generate Ed25519 keypair. Encrypt private key with passphrase. Output public key for distribution.
**Validation:** Keys generated and stored correctly
**Effort:** Medium

#### Task 3.1.3: Implement Skill Signing
**Description:** Create `openclaw skills sign <path>` command. Hash skill content deterministically (sorted, normalized). Sign manifest + hash. Embed signature in package.
**Validation:** Skill signed; signature verifiable
**Effort:** Medium

#### Task 3.1.4: Write Signing Tests
**Description:** Test: sign/verify roundtrip, tampered skill fails, different keys produce different signatures, signature format stable across versions.
**Validation:** All tests pass
**Effort:** Medium

#### Task 3.1.5: Prepare Signing Infrastructure PR
**Description:** Run tests, document key management, write PR.
**Validation:** PR submitted; CI passes
**Effort:** Small

---

### Epic 3.2: Skill Verification

**Success Criteria:**
- Skills verified before loading
- Unsigned skills show warning
- Invalid signatures block loading
- Configurable policy

#### Task 3.2.1: Implement Signature Verification
**Description:** Create verification function. Extract public key fingerprint. Verify signature against manifest + hash. Return verification status with details.
**Validation:** Verification works for signed skills
**Effort:** Medium

#### Task 3.2.2: Create Trusted Key Registry
**Description:** Create ~/.openclaw/trusted-keys.json. Add `openclaw skills trust <key>` command. Add `openclaw skills untrust <key>`. Add list command.
**Validation:** Key trust management works
**Effort:** Medium

#### Task 3.2.3: Integrate Verification into Skill Loading
**Description:** Check signature before skill execution. Implement policies: block unsigned (configurable), always block invalid. Log verification decisions.
**Validation:** Unsigned skill shows warning; invalid blocked
**Effort:** Medium

#### Task 3.2.4: Add Verification Policy Configuration
**Description:** Add `skills.requireSigning: true/false/warn` config. Add per-skill override. Add env var override for CI.
**Validation:** Policies work as configured
**Effort:** Small

#### Task 3.2.5: Write Verification Tests
**Description:** Test: valid signature loads, invalid blocks, unsigned with require=true blocks, unsigned with require=warn warns, trusted key management.
**Validation:** All tests pass
**Effort:** Medium

#### Task 3.2.6: Update Skills Documentation
**Description:** Document signing workflow for skill authors. Document verification policies. Update ClawHub submission requirements if applicable.
**Validation:** Docs complete
**Effort:** Small

#### Task 3.2.7: Prepare Verification PR
**Description:** Run tests, write PR with security rationale.
**Validation:** PR submitted; CI passes
**Effort:** Small

---

## Sprint 4: Prompt Injection Defense

**Goal:** Add layered defenses against prompt injection attacks.

**Deliverable:** Two PRs - input validation layer, output validation layer.

---

### Epic 4.1: Input Validation Layer

**Success Criteria:**
- Pattern-based detection for known attacks
- Encoding normalization
- Configurable sensitivity levels
- Security event logging

#### Task 4.1.1: Research Injection Patterns
**Description:** Catalog known injection techniques: system prompt leaks, instruction overrides, jailbreaks. Document obfuscation methods: Unicode, spacing, multilingual, homoglyphs.
**Validation:** Pattern catalog with 20+ documented patterns
**Effort:** Medium

#### Task 4.1.2: Implement Unicode Normalization
**Description:** Normalize all input to NFC form. Remove zero-width characters. Detect and handle homoglyph substitution. Handle null bytes.
**Validation:** Obfuscated inputs properly normalized
**Effort:** Medium

#### Task 4.1.3: Implement Pattern Detection
**Description:** Create regex-based pattern matcher. Categorize patterns: prompt leak, command injection, context manipulation. Optimize for <1ms per check.
**Validation:** Known patterns detected correctly
**Effort:** Medium

#### Task 4.1.4: Add Sensitivity Configuration
**Description:** Implement levels: low (obvious only), medium (suspicious - default), high (aggressive), paranoid (require approval). Make configurable per-agent.
**Validation:** Levels adjust detection threshold appropriately
**Effort:** Small

#### Task 4.1.5: Implement Security Event Logging
**Description:** Create security event collector. Log blocked inputs with pattern matched and confidence. Rate limit logging. Support OTLP export.
**Validation:** Events logged correctly
**Effort:** Medium

#### Task 4.1.6: Write Input Validation Tests
**Description:** Test known patterns detected, obfuscated patterns detected, legitimate inputs pass, performance under load, each sensitivity level behavior.
**Validation:** All tests pass
**Effort:** Medium

#### Task 4.1.7: Prepare Input Validation PR
**Description:** Run tests, document patterns and configuration, write PR.
**Validation:** PR submitted; CI passes
**Effort:** Small

---

### Epic 4.2: Output Validation Layer

**Success Criteria:**
- Dangerous command patterns detected
- User confirmation for risky operations
- Exfiltration detection
- Clear user notification

#### Task 4.2.1: Catalog Dangerous Output Patterns
**Description:** Document dangerous shell commands: rm -rf, dd, chmod 777, mkfs, etc. Identify credential access patterns. Identify exfiltration patterns: curl with secrets.
**Validation:** Pattern catalog complete
**Effort:** Medium

#### Task 4.2.2: Implement Output Scanner
**Description:** Scan AI-generated commands before execution. Pattern match for dangerous operations. Context-aware: sandbox vs host execution.
**Validation:** Dangerous commands flagged
**Effort:** Medium

#### Task 4.2.3: Add User Confirmation Flow
**Description:** Prompt user before executing flagged commands. Show what was detected and why. Allow override with explicit confirmation. Log all decisions.
**Validation:** Confirmation flow works correctly
**Effort:** Medium

#### Task 4.2.4: Implement Exfiltration Detection
**Description:** Detect secrets in outbound URLs. Detect file uploads from sensitive paths. Block or warn based on configuration.
**Validation:** Exfiltration attempts detected
**Effort:** Medium

#### Task 4.2.5: Write Output Validation Tests
**Description:** Test: dangerous commands flagged, safe commands pass, user confirmation flow, exfiltration detection, false positive rate acceptable.
**Validation:** All tests pass
**Effort:** Medium

#### Task 4.2.6: Prepare Output Validation PR
**Description:** Run tests, document detection logic, write PR.
**Validation:** PR submitted; CI passes
**Effort:** Small

---

## Sprint 5: Integration & Finalization

**Goal:** Final integration testing, security documentation, upstream PR management.

**Deliverable:** All PRs merged or in active review; documentation complete.

---

### Epic 5.1: End-to-End Testing

**Success Criteria:**
- E2E tests for all security features
- Performance benchmarks documented
- Security audit shows improvement

#### Task 5.1.1: Write E2E Security Test Suite
**Description:** Create comprehensive E2E tests: full encryption workflow, skill signing and loading, injection defense end-to-end, combined scenarios.
**Validation:** E2E tests pass
**Effort:** Medium

#### Task 5.1.2: Performance Benchmarking
**Description:** Benchmark startup time with encryption. Benchmark request overhead with validation. Benchmark skill loading with verification. Document results.
**Validation:** Performance acceptable; documentation complete
**Effort:** Small

#### Task 5.1.3: Final Security Audit
**Description:** Run `openclaw security audit --deep`. Compare with baseline from Sprint 0. Document improvements. Address any new findings.
**Validation:** Audit shows improvement; no new critical issues
**Effort:** Small

---

### Epic 5.2: Documentation & Upstream

**Success Criteria:**
- Security documentation complete
- All PRs submitted
- Maintainer engagement active

#### Task 5.2.1: Write Security Documentation
**Description:** Create/update SECURITY.md. Document all new security features. Document configuration options. Add threat model updates.
**Validation:** Docs complete and accurate
**Effort:** Medium

#### Task 5.2.2: Manage PR Reviews
**Description:** Respond to maintainer feedback promptly. Make requested changes. Ensure CI passes. Follow up on stale PRs.
**Validation:** All PRs in active review or merged
**Effort:** Variable

#### Task 5.2.3: Create Security Runbook
**Description:** Document how to enable/disable each security feature. Document troubleshooting steps. Document rollback procedures.
**Validation:** Runbook complete
**Effort:** Small

---

## Appendix A: Testing Strategy

### Unit Tests
- Each function has corresponding test
- Mock external dependencies
- Test edge cases and error paths
- Target: 80% coverage on new code

### Integration Tests
- Test feature combinations
- Real file system (temp directories)
- Real crypto operations
- Target: All critical paths

### E2E Tests
- Full OpenClaw instance
- Real agent interactions
- Security scenario simulation
- Target: All security features

### Bypass Tests
- Each security control tested for bypass
- Obfuscation attempts
- Edge case exploitation
- Target: All known bypass techniques

---

## Appendix B: PR Submission Checklist

For each PR:
- [ ] Single logical change
- [ ] Tests pass locally
- [ ] Linter/formatter pass
- [ ] CHANGELOG updated
- [ ] Documentation updated
- [ ] PR title: "Security: <brief description>"
- [ ] PR description includes:
  - What vulnerability/gap addressed
  - How it's fixed
  - How to test
  - Breaking changes (if any)
  - Configuration options
- [ ] References related issue(s)
- [ ] Feature flag available if applicable

---

## Appendix C: Rollback Procedures

### Credential Encryption
1. Set `security.credentialEncryption: false` in config
2. Run `openclaw credentials decrypt` to restore plaintext
3. Restart OpenClaw

### Skill Verification
1. Set `skills.requireSigning: false` in config
2. Restart OpenClaw

### Prompt Injection Defense
1. Set `security.inputValidation.enabled: false`
2. Set `security.outputValidation.enabled: false`
3. Restart OpenClaw

### Request Timeouts
1. Set `gateway.timeout: 0` for no timeout
2. Restart OpenClaw

---

## Appendix D: Success Metrics

| Metric | Target |
|--------|--------|
| Credential encryption coverage | 100% of credential files |
| Session encryption coverage | 100% of session files |
| Skill signature adoption | Warning for all unsigned |
| Injection detection rate | >95% of known patterns |
| False positive rate | <1% on legitimate inputs |
| Performance overhead | <10% |
| Test coverage (new code) | >80% |
| PR acceptance rate | All PRs merged |

---

## Appendix E: Risk Register

| Risk | Impact | Likelihood | Mitigation |
|------|--------|------------|------------|
| Breaking backward compatibility | High | Medium | Migration tools; feature flags; extensive testing |
| Performance degradation | Medium | Low | Benchmarking; optimization; optional features |
| Crypto implementation bugs | High | Low | Use Node.js crypto; security review; extensive tests |
| Pattern false positives | Medium | Medium | Configurable sensitivity; easy override; logging |
| Upstream rejection | Medium | Low | Early engagement; atomic PRs; follow guidelines |
| Passphrase lock-out | High | Low | Clear documentation; backup procedures |

---

*Document revised after review - January 31, 2026*
