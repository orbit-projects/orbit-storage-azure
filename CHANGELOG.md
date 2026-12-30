# Changelog

Notable changes to `orbit-storage-azure` are recorded here.

## Unreleased

- Remove manifest and source-tree inventories from the architecture guide.

- Remove checkout-specific installation commands from public documentation.
- Describe alpha API stability without reporting current publication state.
- Add an opt-in live Azure Blob integration test for streamed upload, download, listing, and deletion.
- Remove stale local test and build results from the development guide.
- Depend on the collision-free `orbit-projects-storage` distribution; Python imports remain
  `orbit_storage`.
- Install the built wheel and source distribution into isolated targets and import the installed
  package in CI.
- Initial release notes for the async Azure Blob adapter, including managed identity based
  authentication, bounded container listing, streamed downloads, and SDK client lifecycle ownership.
- Documented bounded retry behavior and the application/operator-owned boundary for container
  provisioning, access policy, retention, redundancy, and encryption.
