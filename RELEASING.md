# Releasing `httk-placeholder`

Releases are built and published by GitHub Actions. PyPI authentication uses
Trusted Publishing, so the repository does not need a stored PyPI API token.

## One-time setup

1. Create accounts on [PyPI](https://pypi.org) and
   [TestPyPI](https://test.pypi.org), and enable two-factor authentication.
2. In the GitHub repository settings, create environments named `pypi` and
   `testpypi`. Configure a required reviewer for `pypi` (and optionally for
   `testpypi`); restricting the `pypi` environment to tags matching `v*` is
   also recommended.
3. On PyPI, add a pending GitHub Trusted Publisher with these values:

   - PyPI project name: `httk-placeholder`
   - Owner: `httk`
   - Repository: `httk-placeholder`
   - Workflow: `release.yml`
   - Environment: `pypi`

4. Add the corresponding pending publisher on TestPyPI, using the environment
   `testpypi` instead.

A pending publisher creates the project during its first upload. It does not
reserve the project name before then.

## Prepare and check a release

Set `project.version` in `pyproject.toml` to the intended release version, then
run the complete preparation from a Python 3.12+ environment:

```console
make release-prepare VERSION=v0.1.0
```

`VERSION` is required and must equal `v` followed by `project.version`; a mismatch stops
before preparation changes anything. The repository carries its own
`tools/check_release.py`, so this command needs no sibling checkout or newly
published core tooling release. Git, make, network access and the tools
listed in [the checker instructions](tools/README.md) are required.

Preparation snapshots the current candidate, including uncommitted source
changes, and checks it in disposable environments with published dependencies.
It refreshes the documentation lock and inventories, runs development-only CI,
the normal test suite on Python 3.12, 3.13, 3.14, and 3.15, the full release checks,
a separate locked documentation build, and a fresh wheel installation without
extras. Logs, dependency versions and artifacts remain in the reported output
directory.

After all gates pass, review the refreshed documentation inputs and the
verified candidate, then commit the intended release files. Sign and tag that
commit, push it and the tag, and create the GitHub release. Preparation does
not perform those publication steps. Repeat preparation if the candidate
changes after verification.

`make release-check` remains available for the local CI, strict documentation
and distribution checks. It prints the remaining preparation and publication
steps on success; that local check alone does not establish isolated release
readiness.

Every internal dependency must already be published on PyPI at a version
satisfying this project's dependency floors, with its release documentation
available. The development documentation bootstrap fallback does not satisfy
these release gates.

Versions on package indexes are immutable. Use a new development or release
candidate version when repeating an upload, for example `0.1.0rc1` followed by
`0.1.0`.

## TestPyPI

Run the **Publish package** workflow manually in GitHub Actions. A manual run
publishes to TestPyPI only. To retry a TestPyPI upload without committing a version bump, pass the
optional `version_suffix` workflow input (e.g. `.post1` or `rc2`); it is
appended to `project.version` for that build only.
When the workflow run has completed (approving the
`testpypi` environment first, if it has a required reviewer), test the artifact
in a fresh environment:

```console
python -m venv /tmp/httk-placeholder-test
/tmp/httk-placeholder-test/bin/python -m pip install \
  --index-url https://test.pypi.org/simple/ \
  --extra-index-url https://pypi.org/simple/ httk-placeholder==0.1.0
/tmp/httk-placeholder-test/bin/python -c "import httk.placeholder"
```

Replace `0.1.0` with the version being tested. Unlike `httk-core`, `httk-placeholder`
has a runtime dependency (`httk-core`), so `--no-deps` is not appropriate here:
`import httk.placeholder` pulls in `httk.core` at import time. The
`--extra-index-url` lets pip resolve that dependency from the real PyPI while
the package under test comes from TestPyPI.

## PyPI

1. Complete `make release-prepare VERSION=v0.1.0` and commit the verified candidate,
   including the refreshed documentation inputs.
2. Push the commit and create a GitHub release whose tag is `v` followed by the
   package version, for example `v0.1.0`.
3. Publish the GitHub release. Publishing triggers both `release.yml` and
   `docs-release.yml`; the latter validates tag/package-version/lock
   consistency and publishes the immutable `vX.Y.Z/` documentation tree.
   Approve the protected `pypi` environment.
4. Verify the release from a fresh environment with `pip install httk-placeholder`.

The workflow rejects a Git tag that does not match `project.version`, rebuilds
the distributions from the tagged source, checks them, and publishes them via
PyPI Trusted Publishing.

## Repairing a generated release site

`docs-repair.yml` is reserved for replacing a known-bad generated artifact
after the tagged source and locked build have been verified. It is manually
triggered for one `vX.Y.Z` tag and requires approval from the protected
`docs-repair` GitHub environment; it does not change package source or release
immutability policy.

## Half-published states

Documentation publishes when the GitHub release is published, independently of
the approval of the `pypi` environment. If PyPI publication is abandoned after
the release is published, handle the published documentation version through
the environment-approved repair path. This ordering is an
intentional choice in the versioned-documentation plan. Until the version is on
PyPI, `docs-release.yml` treats a re-published release of the same tag as a
repair and replaces its earlier `vX.Y.Z/` tree; once the version is on PyPI the
tree is immutable.
