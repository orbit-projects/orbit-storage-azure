# Changelog

Notable changes to `orbit-storage-azure` are recorded here.

## Unreleased

- Drain active transfers and close open download streams before shutting down Azure clients.
- Depend on the collision-free `orbit-projects-storage` distribution; Python imports remain
  `orbit_storage`.
- Install the built wheel and source distribution into isolated targets and import the installed
  package in CI.
- Initial release notes for the async Azure Blob adapter, including managed identity based
  authentication, bounded container listing, streamed downloads, and SDK client lifecycle ownership.
- Documented bounded retry behavior and the application/operator-owned boundary for container
  provisioning, access policy, retention, redundancy, and encryption.
