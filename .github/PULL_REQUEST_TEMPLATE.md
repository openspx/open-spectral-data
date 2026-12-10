## What this changes

<!-- One or two sentences. If this touches a code-owner path, link the approved issue. -->

## Type of change

<!-- Tick exactly one. -->

- [ ] New record(s)
- [ ] Edit to existing record(s)
- [ ] Deletion of record(s)
- [ ] Non-record change (docs, scripts, guardrails)

## Scope

One concern per pull request: something a reviewer can read in one sitting.

Caps: at most 20 records, under ~500 changed lines excluding generated pages.
A contract change (`datasets/controlled-vocab.yaml`, `datasets/RECORD-FORMAT.md`,
`scripts/`) and a refactor each get their own PR, never bundled with records.

- [ ] This PR covers one concern and stays within the caps.

### Commits

- [ ] Each record — new or edited — is its own commit; no commit spans two records.
- [ ] The PR does not commit generated pages (`datasets/README.md`, `datasets/index/**`).
  `main` regenerates them after merge, and CI rejects a PR that touches them.

### Deletions

<!-- Deletion PRs only. -->

- [ ] The record is deleted in its own pull request, not alongside other changes.
- [ ] The PR states why, and where the content went.

## Evidence

- [ ] Every changed or new claim cites a source (DOI, URL, or provider document).
- [ ] `last_verified` is set only where the source was opened during this work; otherwise
  it stays `null` and `verification_notes` explains why.

## Verification

```bash
uv run scripts/validate_records.py --records-only
```

<!-- Paste the validator output. Expected: 0 errors. -->

## Notes for the reviewer

<!-- Review the base...head net diff rather than individual commits.
     What a reviewer should not assume: rewrites, renumbered fields, removed caveats,
     records you deliberately left alone. -->
