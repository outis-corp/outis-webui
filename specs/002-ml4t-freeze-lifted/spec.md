# Spec: ML4T freeze lifted in the chat spec
**Created**: 2026-12-22 | **Status**: Ready | **Issue**: outis-owui#91 | **Level**: L1 | **Goal**: G1

## Problem
The ML4T course is finished, but the docs and rules still say the course environment is frozen until 25 December 2026.

## Change
`tests/outis/specs/SPEC-chat-behaviour.md`: the ml4t-env PDF gap is now "not planned", because the container is being retired.

## Acceptance
No `25 Dec` left in `tests/outis/specs`.

## Rollback
Revert the PR.

## Self-healing
Not applicable: text only, nothing that runs on a machine changes.
