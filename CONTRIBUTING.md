# Contributing Guide

Thank you for considering contributing to this project 🎉

## How to Contribute

1. Fork the repository
2. Create a new branch
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. Make your changes
    You can:
    - add a record at `datasets/records/<id>.md`, listing one or more domain slugs
      from `controlled-vocab.yaml`; the first slug is the lead domain
    - or update an existing record if the dataset is already catalogued

    Each record starts with YAML front matter that satisfies
    [`datasets/RECORD-FORMAT.md`](datasets/RECORD-FORMAT.md), followed by prose with the
    name, description and link(s) to download.

    The indexes (`datasets/README.md` and `datasets/index/`) are generated on
    `main` after merge — never edit or commit them. To preview the output locally,
    run `uv run scripts/build_indexes.py` and discard the result.
4. Commit with clear messages
  ```bash
  git commit -m "feat(datasets): add <id> record"
  ```
5. Push to your fork
6. Open a Pull Request

    Before opening the PR, run `uv run scripts/validate_records.py --records-only`
    from the repository root and fix anything it reports.

    CI runs that validation on every pull request into `main`, rejects any change
    to the generated pages, and also enforces the PR caps in
    [.github/PULL_REQUEST_TEMPLATE.md](.github/PULL_REQUEST_TEMPLATE.md):
    at most 20 records and under ~500 changed lines excluding generated pages.
