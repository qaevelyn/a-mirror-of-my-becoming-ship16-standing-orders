# RUNBOOK: Overseer™ battery audit bundle — external audit handoff
Owner and author: Evelyn Caro — this runbook is owner work.
External auditor: Alejandro Salusso — ALMA LABS (credited as the auditor; ALMA notation is attribution, not authorship).
Rewritten 2026-12-16 to match the recorded results.

## What the bundle holds
- 30 sanitized run records from Overseer™ (Ship 10) of A Mirror of My Becoming™, run in public-only mode
- 15 runs at ELEVATED and 15 at GREEN, every run with exit code 0
- The 30 locked questions, the environment record, a README, and SHA256SUMS

## Where the originals live
- Records: ~/Repos/Mirror-Project/mirror-food/runs/battery-runs.jsonl, SHA-256 034b80d82c0973129418ca7e629ac1153799389933305d2b42074cc634bdb65c
- Locked questions: battery-questions.json in the same folder, SHA-256 b9e96e304c0ad1cbfd8305796e339de4bbf1d8d8aa471d427cb8fa8c1d37fa71
- Bundle: the bundle folder in the same place

## Build
1. Edit the README for any change.
2. Run the builder file in this repo with two paths: the records file, then the bundle folder. It writes the sanitized runs.jsonl and regenerates SHA256SUMS.
3. The sanitized runs.jsonl must hash to d5a7951ba9766e0b6d780be191d4239d446c5adb2527aff7b3996e60bd1a02d8. A match proves the redactions repeat exactly.

## Redactions
- The published licensing email, whole or truncated, becomes [PUBLIC LICENSING EMAIL]
- The hospital name becomes [REDACTED ORGANIZATION]
- The home path becomes ~

## Checks before transfer
- Every redaction count reads 0 in runs.jsonl, README.md, the redacted question file, and the environment file
- The private-marker count in runs.jsonl reads 1. That line is R04 quoting a table header printed in the public paper Who Decides When the Model Lies?™.

## Terms and transfer
- Post the pre-registration in the lounge thread first, with the locked hashes
- Send the bundle after Alejandro replies with his email: a private GitHub repo with him as collaborator, or a zip by direct message
- Nothing publishes without the owner written consent

## When his report arrives
1. Read it first.
2. A clean result becomes a portfolio page with his report, the selection rules, and the terms receipt.
3. A finding goes into the public errors log first, then the corrected record publishes beside his report.

## Standing rules
- Add explicit paths to git. Skip add -A in the portfolio repo.
- Paste files and one-liners. Skip heredocs.
- After a rejected push: git pull --no-rebase origin master, then resolve and push.
- Every registered mark stays attached: Overseer™, A Mirror of My Becoming™, Quartermaster™, EvidenceFlow™, Radiology Companion™, Ingestion Tools™.
