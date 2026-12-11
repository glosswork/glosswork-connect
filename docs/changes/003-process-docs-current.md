# 003: The process documents describe the current process

| | |
| --- | --- |
| Issue | #3 |
| Branch | `3-process-docs-current` |
| Depends on | nothing |

## Why

The documents say every change takes the full path with a separate verifying session and
"There is no fast lane". The process now has a light lane by default, one adversarial pass
on full-lane plans, no verifier run (CI is the independent check), one full local test run at
the end, and a pull request opened without waiting for CI.

## Premises

P1. The three documents describe the old process. Read at `CONTRIBUTING.md` ("There is no
fast lane") and `AGENTS.md` ("How to work here").

## What changes

`AGENTS.md`, `CONTRIBUTING.md` and `docs/changes/README.md`. Documents only.

## What does not change

The branch and commit naming, the plugin validate gate, the harness gate, the maintainer's
merge.

## Constraints

No em dashes. No personal names or addresses.

## Checklist

- [x] Rewrite the lanes, adversarial pass, verification and test-run rules in the three documents.
- [x] Run the Accept block.

## Accept

- AC1. `grep -rn -i "no fast lane" AGENTS.md CONTRIBUTING.md docs/changes/README.md` exits 1.
- AC2. `uv run pytest -q` exits 0.

## Adversarial pass

Skipped: light lane, documents only.

## Deviations from the approved plan

None.

## Durable content moved out of this plan

The three documents above.

## Accept output

- AC1: `grep -rn -i "no fast lane" AGENTS.md CONTRIBUTING.md docs/changes/README.md` exit 1.
- AC2: `uv run pytest -q` exits 0 once the plan file is deleted (`tests/test_layout.py` requires `docs/changes/` to hold only its README); see the pull request for the count.
