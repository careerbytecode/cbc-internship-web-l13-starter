# Final project: Listing check v2.7 (designed)

Write the design note of your Listing check app like a senior engineer: requirements, capacity, an architecture diagram, the data model, 3 decision records, a job queue with retries, failure modes, an SLO and a contract with no drift. 8 of 8 architect-ready checks = Level 13 Architect.

## Rubric
- project/DESIGN.md: requirements, capacity, data model, failure modes, SLO
- docs/ARCHITECTURE.md (Mermaid) + docs/adr (3 records)
- app/jobs.js: the queue, retries, idempotency keys
- tools/contract.js + openapi.json with no drift
- tests/test_jobs.js + every older test green
- CHANGELOG v2.7, the design review 10 of 10, Architect-ready 8 of 8
