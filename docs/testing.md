# Testing

Tests live under `tests/`, split by what they need installed:

- `tests/module/`: tests that import only the httk distributions this
  repository declares (`project.dependencies` and the `dev`/`ci` extras).
  GitHub CI installs `.[dev,ci]` and runs these.
- `tests/integration/`: tests that need further httk distributions, imported
  unconditionally (no availability guards). Create the directory when the
  first such test appears.

`tools/check_test_layout.py`, run by `make lint`, enforces the split.

## Profiles

Budgets assume `pytest -n 4`, which `pyproject.toml` configures by default.

- **normal** (`make test`, `make test_fastfail`): what `make ci` runs, in
  GitHub CI and in the release matrix. At most 10 minutes in total and
  30 seconds per test. Tests marked `extended` are skipped.
- **extended** (`make test-extended`): adds tests marked `extended` and
  runs profile-scaled tests at `HTTK_TEST_PROFILE=extended` depth. At most
  10 more minutes and 60 seconds per test. `make test-all` runs it
  (fail-fast) together with the integration tests; `make ci` does not.
- **full** (`make test-full`): a module with slow exhaustive checks adds a
  `full` marker and target. Automation never runs this profile.

Reduce a slow test by keeping what it checks: share expensive setup, run a
representative subset in the extended profile, and scale one parametrized
test by profile rather than duplicating it.

Tests marked `timing` assert a wall-clock limit. They run serially after the
parallel pass, and their limits go through `time_limit()` from
`tests/conftest.py`, which scales them on shared CI runners.

All test targets run under `python -m httk.core.memguard`, which stops the
process group when it exceeds its memory budget (8 GiB for the normal
profile, 24 GiB otherwise). Set `HTTK_TEST_MAX_PSS_GB` to override it when
diagnosing a failure.

`tests/module/test_examples.py` runs every script under `examples/` in a
subprocess. An example that never returns declares
`HTTK_EXAMPLE_NO_AUTORUN = True`; one that needs optional imports lists them
in `HTTK_EXAMPLE_REQUIRES`.

## Targets

| Target | Runs |
| --- | --- |
| `make ci` | format check, lint, mypy, pyright, then the normal profile |
| `make ci-all` | `make ci`, then the integration tests |
| `make test-all` | the extended profile (fail-fast), then the integration tests |
| `make benchmarks` | the opt-in timing harness in `benchmarks/` |

Benchmarks measure and assert nothing; no gate runs them, and correctness
checks do not belong there.
