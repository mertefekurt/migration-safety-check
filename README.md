# migration-safety-check

This project is now part of [recordlint](https://github.com/mertefekurt/recordlint) as `recordlint check migration-safety-check`. This repository is archived.

Review SQL migration notes for destructive operations and rollout gaps.

It is a small command-line checker with no dependencies. Give it a file of short, plain-language records and it reports the ones that match a known problem.

## Checks

| Rule | Severity | Problem | Suggested fix |
| --- | --- | --- | --- |
| `drop-operation` | high | Destructive migration operation detected | Use expand-contract rollout and verify backups before deploy |
| `missing-rollback` | medium | Rollback plan is missing | Add rollback or recovery steps to the migration plan |
| `no-transaction` | low | Transaction behavior is unclear | State whether the migration can run transactionally |

## Install

Requires Python 3.11 or newer.

```bash
git clone https://github.com/mertefekurt/migration-safety-check.git
cd migration-safety-check
python -m pip install .
```

## Example

`examples/sample.txt` contains:

```text
ALTER TABLE users DROP COLUMN legacy_id; rollback missing; transaction none
```

```bash
migration-safety-check examples/sample.txt
```

```text
# migration-safety-check report

- risk level: **high**
- score: `9`
- records scanned: `1`

## Findings

- **high** `drop-operation` in `line:1`: destructive migration operation detected
  - next: Use expand-contract rollout and verify backups before deploy.
- **medium** `missing-rollback` in `line:1`: rollback plan is missing
  - next: Add rollback or recovery steps to the migration plan.
- **low** `no-transaction` in `line:1`: transaction behavior is unclear
  - next: State whether the migration can run transactionally.
```

A record that passes every check looks like this:

```text
ADD COLUMN display_name nullable; backfill batched; rollback documented
```

## Options

- Input can be plain text (one record per line), CSV, JSON, or JSONL. The format is taken from the file extension; override it with `--format`.
- `--json` prints JSON instead of Markdown, and `--out FILE` writes the report to a file.
- `--fail-on low|medium|high` sets the lowest severity that fails the run (default: `high`).

Exit codes: `0` nothing at or above the threshold, `1` unreadable input, `2` findings at or above the threshold.

## Limitations

The rules are regular expressions over text ([rules.py](src/migration_safety_check/rules.py)). They recognise specific wording and do not parse real configuration or source files, so a clean report only means that none of these phrases appeared.

## Development

```bash
python -m pip install -e ".[dev]"
pytest
ruff check .
```

## License

[MIT](LICENSE)
