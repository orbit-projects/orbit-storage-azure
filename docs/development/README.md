# Orbit Storage Azure: development

This package declares support for `>=3.11,<3.15` in `pyproject.toml`. That declaration is distinct from evidence that hosted CI ran.

Use the checks for each language manifest present in this repository:

### Python package

```bash
python -m pip install -e '.[dev]' build
pytest
ruff check src tests
ruff format --check src tests
mypy
python -m pip install --upgrade 'setuptools>=84.1.0'
python -m pip_audit --skip-editable --progress-spinner off
```

The opt-in live Azure test uses the real async SDK and the identity selected by
`DefaultAzureCredential`. Point it only at a disposable, dedicated container. Set:

| Variable | Purpose |
| --- | --- |
| `ORBIT_AZURE_TEST_ACCOUNT_URL` | Blob service URL, such as `https://<account>.blob.core.windows.net`. |
| `ORBIT_AZURE_TEST_CONTAINER` | Existing container dedicated to integration checks. |
| `ORBIT_AZURE_TEST_PREFIX` | Dedicated object-name prefix within that container. |

The identity needs permission to create, read, list, and delete blobs within the test scope. The
container must already exist; the test does not create or remove it. Credentials come from the
standard Azure Identity chain. The test generates a unique object name and deletes that object in
cleanup. Do not point it at a shared or production container.

## Release readiness

Before publishing a release, review the following evidence for the exact source revision and
dependency set:

- Confirm the declared Python range and the hosted CI matrix cover each supported interpreter.
  Keep package builds and dependency-audit results attached to the release revision. CI also
  installs each built archive into a separate temporary target without resolving dependencies and
  verifies imports from both; a local run does not replace hosted CI evidence.
- Check the supported `azure-storage-blob` and `azure-identity` versions against the async methods,
  retry options, and response lifecycle used by this adapter. Update dependency constraints and
  compatibility coverage together when those APIs change.
- Preserve fake-client coverage for bytes and async-iterable uploads, conditional downloads using
  the metadata ETag, paginated listing, invalid stream chunks, transfer-slot release, retry bounds,
  plugin access checks, and cleanup after partial close failures. These checks validate adapter
  mapping and lifecycle behavior; they do not establish Azure service behavior.
- Review the transfer-memory bound and the maximum retry backoff against the intended workload.
  Callers must close streamed downloads, and retrying an upload can leave an ambiguous result after
  a transport failure; document reconciliation expectations for applications using stable object
  keys.
- Review the CLI access check and deployment guidance for least-privilege blob-list permission,
  identity selection, TLS, and secret handling. Azure role assignments, network policy, container
  provisioning, retention, redundancy, encryption, and recovery remain deployment responsibilities.
- Verify package metadata, changelog, README installation instructions, and the optional Core plugin
  extra match the release artifact. The package is currently alpha; do not describe its API as
  stable or imply live Azure validation was performed unless the opt-in test was actually run.

Live Azure checks are optional and require an explicitly configured disposable account and
container. Never point them at a shared or production store. When no live check is run, report
static review, fake-client checks, and provider-backed checks separately; do not claim live
provider behavior was exercised.

## Contribution expectations

Add focused regression coverage for behavior changes. Update the README and relevant guide when a contract, configuration option, security property, lifecycle rule, or operational assumption changes. Report the exact versions and services exercised; local checks do not imply hosted CI or release validation.
