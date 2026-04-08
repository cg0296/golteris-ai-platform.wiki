# Golteris Wiki

Code-accurate documentation for the application as it exists in this repository on April 8, 2026.

This wiki is intentionally implementation-first. It documents:

- what is mounted and reachable at runtime
- what the database models actually contain
- what the frontend actually renders
- what the worker actually does
- what is partially implemented or inconsistent

Use this wiki as the reconstruction spec if you want another engineer or AI to recreate the same app shape.

## Recommended Reading Order

1. [[Reconstruction Spec]]
2. [[Implementation Reference]]
3. [[API Contract]]
4. [[Data Model DDL]]
5. [[Frontend Implementation]]
6. [[Request Lifecycle]]
7. [[Environment Setup Runbook]]
8. [[Known Gaps and Current Behavior]]

## Scope Notes

- Source of truth for current schema is `backend/db/models.py`.
- Source of truth for active HTTP surface is `backend/main.py` plus mounted routers.
- Source of truth for frontend behavior is `frontend/src/main.tsx`, page files, hooks, and mounted components.
- This wiki documents mismatches too. If code comments claim behavior that is not enforced in code, the wiki calls that out explicitly.

## Supporting Repo Docs

- [README](https://github.com/cg0296/golteris-ai-platform/blob/master/README.md)
- [REQUIREMENTS.md](https://github.com/cg0296/golteris-ai-platform/blob/master/REQUIREMENTS.md)
- [DEVELOPMENT-WORKFLOW.md](https://github.com/cg0296/golteris-ai-platform/blob/master/DEVELOPMENT-WORKFLOW.md)
- [TESTING-WORKFLOW.md](https://github.com/cg0296/golteris-ai-platform/blob/master/TESTING-WORKFLOW.md)
- [PROJECT-PLAN.md](https://github.com/cg0296/golteris-ai-platform/blob/master/PROJECT-PLAN.md)
