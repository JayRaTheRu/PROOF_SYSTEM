# PROOF Lite Bootstrap Template

Purpose: Lightweight documentation system for smaller or fast-moving projects while preserving traceability.

## Agent Instruction (Run First)
When this file is present, do the following:

1. Create `AGENTS.md` in project root if missing.
2. Create `PROOF/` folder if missing.
3. Create the following files (if missing) and populate with starter content:
   - `PROOF/REQUIREMENTS.md`
   - `PROOF/DECISIONS.md`
   - `PROOF/LOG.md`
4. Keep PROOF docs private/internal only (never public routes/sitemaps/robots entries).
5. Follow the lightweight update rules below.

## AGENTS.md Lite Starter (Root)
Use this structure when creating `AGENTS.md`:

### Purpose
- Define how work is done.
- Separate process from product scope.

### Hierarchy of Truth
1. `PROOF/REQUIREMENTS.md`
2. `PROOF/DECISIONS.md`
3. `AGENTS.md`
4. Code

### Startup Sequence
1. Read `AGENTS.md`
2. Read `PROOF/REQUIREMENTS.md`
3. Read `PROOF/LOG.md`

### Update Rules
After meaningful changes:
- Always update `PROOF/LOG.md`
- Update `PROOF/DECISIONS.md` when choices alter behavior/architecture/scope
- Update `PROOF/REQUIREMENTS.md` only when product contract changes

### Lite Definition of Done
- Build passes
- Core page/flow works
- No obvious accessibility regression
- PROOF docs updated

## PROOF Lite File Starters

### `PROOF/REQUIREMENTS.md`
```md
# Requirements

Last updated: YYYY-MM-DD

## Mission
- 

## Must-Have Scope
- 

## Out of Scope
- 

## Acceptance Criteria
- [ ] Build passes
- [ ] Core flow works
- [ ] No runtime errors on main routes

## Open Questions
- None.
```

### `PROOF/DECISIONS.md`
```md
# Decisions

## Entry Template
Date: YYYY-MM-DD
Decision:
Rationale:
Impact:

## Entries
```

### `PROOF/LOG.md`
```md
# Work Log

## Entry Template
Date: YYYY-MM-DD
Changed:
Why:
Verified:
Follow-ups:

## Entries
```

## Notes
- Keep docs short and current.
- Add detail only where it prevents repeated mistakes or ambiguity.
