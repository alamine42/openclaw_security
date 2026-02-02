# Claude Code Project Instructions

## Project Overview

This project contributes security improvements to OpenClaw (github.com/openclaw/openclaw), an autonomous AI assistant platform with 134k stars powering 770K+ agents.

## Task Management

**IMPORTANT: Always use Beads for task management.**

1. Before starting work, run `bd ready` to see available tasks
2. When picking up a task, set it to **In Progress**: `bd update <id> -s in_progress`
3. When completing a task, set it to **Done**: `bd update <id> -s done`
4. To see all tasks: `bd list`
5. To see task details: `bd show <id>`

## Key Files

- `SPEC.md` - Original project specification
- `IMPLEMENTATION_PLAN.md` - Detailed sprint/task breakdown (v2, reviewed)
- `AGENTS.md` - Landing-the-plane instructions for agents

## Development Workflow

1. **Check tasks**: `bd ready` to find next task
2. **Claim task**: `bd update <id> -s in_progress`
3. **Do the work**: Follow task description and validation criteria
4. **Test**: Ensure validation criteria are met
5. **Complete task**: `bd update <id> -s done`
6. **Commit**: Make atomic commits per task

## Sprint Structure

- **Sprint 0**: Setup & Reconnaissance (environment, codebase mapping, maintainer engagement)
- **Sprint 1**: GatewayClient Timeout Fix (quick win PR)
- **Sprint 2**: Credential & Session Encryption (two PRs)
- **Sprint 3**: Skill Signing & Verification (two PRs)
- **Sprint 4**: Prompt Injection Defense (two PRs)
- **Sprint 5**: Integration & Finalization (E2E tests, docs)

## PR Strategy

- One logical change per PR
- Reference issue numbers
- Include tests
- Update CHANGELOG
- Follow OpenClaw contribution guidelines

## Security Considerations

- Never commit credentials or secrets
- Use feature flags for new security controls
- Ensure rollback procedures documented
- Test bypass attempts for each security control
