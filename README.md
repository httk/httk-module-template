# *httk-[placeholder]*

*httk-[placeholder]* is a [*httk₂*](https://github.com/httk/httk2) module
template for [placeholder functionality]. Replace the placeholder namespace
and description as the module takes shape.

When instantiating the template, rename in all of:

- every `placeholder` occurrence in tracked files (`git grep placeholder`),
  including the package directories `src/httk/placeholder/` and
  `src/httk/registry/io/placeholder/` and the dataset identifier
  `"httk.placeholder.example_dataset"`;
- the bracketed `httk-[placeholder]` forms in this file (remove the brackets);
- the repository name: `pyproject.toml` and `docs/versioning.toml` give the
  repository URL as `httk-placeholder`, and the `.github/` workflows use that
  name as PyPI name, docs slug and staging path, so the rename above covers
  them when the repository is named after the distribution.

Then list the module's internal `httk-*` dependencies in `pyproject.toml`,
`docs/versioning.toml`, the `docs/conf.py` intersphinx mapping, both
dependency loops and the `checks` mapping of `.github/workflows/docs.yml`, and
the declared distributions named in `tests/README.md`, then refresh the documentation
inputs with `make docs-lock docs-inventories` (network targets). Keep
`tools/check_release.py`, `tools/README.md` and `tools/check_test_layout.py`
byte-identical to the other runtime modules. Development happens on a `develop`
branch; `main` advances through releases.

## Description

This template starts a small httk module with packaged data and report-channel
diagnostics.

## Install

```console
python -m pip install httk-placeholder
```

For local development:

```console
python -m pip install -e ".[dev,ci,docs]"
```

## Development

`make ci` runs the format check, lint (ruff, pydoclint and the test-layout
check), mypy, pyright and the normal test profile; GitHub CI runs the same.
`make test-all` runs the extended profile and the integration tests, and
`make ci-all` runs `make ci` plus the integration tests. Tests that need only
this repository's declared httk dependencies live in `tests/module/`; tests
that need further httk distributions go in `tests/integration/`. See
[tests/README.md](tests/README.md) and `docs/testing.md` for the profiles and
their time budgets.

`make docs` builds the strict documentation, executing the notebooks and
generating one page per script in `examples/`. Release preparation is
described in [RELEASING.md](RELEASING.md).

## Reporting

Library code logs with `logging.getLogger(__name__)`, which places modules
under the `httk.*` reporting hierarchy. Applications call
`httk.core.report.configure_reporting` for console output; servers can collect
records per task with `httk.core.report.collect_reports`.

## Packaged datasets

Package data through `httk.core.DatasetLoader` and load it lazily on
first access. A plain JSON document yields `.data` with `.meta`/`.index` set
to `None`; a structured JSON-LD document yields `.meta` and, when it declares
indices, `.index`.

## Registry

When the module exposes a reader, writer, format adapter, serializer, command,
provider, record, schema, simulation-code support or scheduling algorithm, add
an import-light shim under one of the six reserved tiers:
`httk.registry.cli.<module>`, `httk.registry.codes.<module>`,
`httk.registry.entries.<module>`, `httk.registry.io.<module>`,
`httk.registry.scheduling.<module>`, or `httk.registry.schemas.<module>`. Tier
directories have no `__init__.py`. The template includes an inactive reader
example under the `io` tier:

```python
# from httk.core.register import register_reader
#
# register_reader(
#     name="placeholder",
#     reader="httk.placeholder.io:load",  # lazy "module:callable" — must exist when uncommented
#     extensions=(".placeholder",),
# )
```

For entry-type schemas, use `register_entry_type_definition`; property schemas
use `register_property_definition`. See the
[httk-core documentation index](https://docs.httk.org/httk-core/) for registry
tiers, identity rules, and module layout.
