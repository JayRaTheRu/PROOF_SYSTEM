# PROOF Full Bootstrap Template

Purpose: Use this file in a new project to bootstrap a complete internal documentation system and operating rules.

## Agent Instruction (Run First)
When this file is present, do the following in order:

1. Create `AGENTS.md` in project root if missing.
2. Create `PROOF/` folder if missing.
3. Create the following files (if missing) and populate with starter content:
   - `PROOF/REQUIREMENTS.md`
   - `PROOF/DECISIONS.md`
   - `PROOF/LOG.md`
   - `PROOF/RELEASES.md`
   - `PROOF/MEASUREMENTS.md`
   - `PROOF/BRAND_PROMPTS.md`
4. Confirm these files are private/internal only and are never exposed as routes, sitemap entries, robots entries, or public docs.
5. Follow the update rules in this template after every meaningful change.

## AGENTS.md Starter (Root)
Use this structure when creating `AGENTS.md`:

### Purpose
- Define how contributors/agents work in this repository.
- Keep process separate from product scope.

### Hierarchy of Truth
1. `PROOF/REQUIREMENTS.md`
2. `PROOF/DECISIONS.md`
3. `AGENTS.md`
4. Code

### Conflict Rule
- If docs conflict: REQUIREMENTS > DECISIONS > AGENTS > Code.
- Pause implementation, log conflict in `PROOF/LOG.md`, propose resolution.

### Startup Sequence (Every Task)
1. Read `AGENTS.md`
2. Read `PROOF/REQUIREMENTS.md`
3. Read `PROOF/DECISIONS.md` if UX/IA/architecture/SEO/strategy is touched
4. Read `PROOF/LOG.md`

### Uncertainty + Scope Expansion
- Do not infer missing requirements.
- Log ambiguity in `PROOF/LOG.md`.
- Add open questions to REQUIREMENTS.
- Stop implementation in ambiguous/scope-expansion areas until clarified.

### Documentation Update Rule
After every meaningful change:
- Always update `PROOF/LOG.md`
- Update `PROOF/DECISIONS.md` when decisions change behavior/structure/strategy
- Update `PROOF/REQUIREMENTS.md` only when product contract changes
- Update `PROOF/RELEASES.md` on production deploys
- Update `PROOF/MEASUREMENTS.md` after milestones/releases
- Update `PROOF/BRAND_PROMPTS.md` when a prompt asset is reused 2+ times

### Definition of Done
- Build passes
- Critical routes/features work
- Accessibility not regressed
- Metadata/schema/canonicals still valid (if applicable)
- PROOF docs updated per rules

## PROOF File Starters

### `PROOF/REQUIREMENTS.md`
```md
# Requirements

Last updated: YYYY-MM-DD

## Mission
- 

## Audience
- 

## Required Scope
- 

## Optional Scope
- 

## Non-Goals
- 

## Acceptance Criteria
- [ ] Build passes
- [ ] Core flows render without runtime errors
- [ ] Accessibility baseline maintained
- [ ] SEO/schema/canonical checks pass (if applicable)

## Proposed Additions
- None.

## Open Questions
- None.
```

### `PROOF/DECISIONS.md`
```md
# Decisions

Purpose: Track meaningful decisions and rationale.

## Entry Template
Date: YYYY-MM-DD
Decision:
Rationale:
Impact:
Links/Refs (optional):

## Entries
```

### `PROOF/LOG.md`
```md
# Work Log

Purpose: Human-readable changelog for continuity.

## Entry Template
Date: YYYY-MM-DD
Changed:
Why:
Verified:
Follow-ups:

## Entries
```

### `PROOF/RELEASES.md`
```md
# Releases

Rule: Log every production deployment.

## Entry Template
Date/time (TZ):
Environment:
Commit Hash:
Summary:
Notes:
Known issues:
Rollback plan:
```

### `PROOF/MEASUREMENTS.md`
```md
# Measurements

Purpose: Baselines/checkpoints for quality and outcomes.

## Entry Template
Date: YYYY-MM-DD
Phase/Milestone:
Build/Lint/Test status:
Performance notes:
Accessibility notes:
SEO/Schema notes:
Conversion/usage notes:
Next actions:
```

### `PROOF/BRAND_PROMPTS.md`
```md
# Brand Prompts

Purpose: Store reusable prompt assets used 2+ times.

## Entry Template
Date: YYYY-MM-DD
Prompt Name:
Use Case:
Prompt:
Guardrails:
Notes:
```

## Suggested Setup Command (Optional)
If using an agent, it may run equivalent file creation commands and then fill these templates.

## Notes
- Keep entries concise, factual, and dated.
- Prefer updating existing entries over creating duplicate intent.
- Never treat code as the source of truth for intent.
