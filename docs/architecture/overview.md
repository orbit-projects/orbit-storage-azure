# Orbit Storage Azure: architecture and boundaries

## Responsibility

`orbit-storage-azure` is an optional Azure Blob Storage adapter for the provider-neutral
`orbit-storage` capability. It lives outside Orbit Core and is installed only by applications that
select this provider.

The optional `[core]` extra adds the lifecycle plugin; direct adapter use does not require Core.

```python
from orbit import Application, ApplicationConfig
from orbit_storage_azure import AzureBlobConfig, AzureBlobObjectStore
from orbit_storage_azure.plugin import AzureBlobStorePlugin

application = Application(ApplicationConfig(name="orders"))
store = AzureBlobObjectStore(
    AzureBlobConfig(
        account_url="https://example.blob.core.windows.net",
        container="orders-data",
    )
)
application.plugins.register(AzureBlobStorePlugin(store))
```

The adapter uses Azure's async Blob SDK, authenticates through `DefaultAzureCredential`, and owns
the SDK credential/client lifecycle. Configure workload identity, managed identity, or another
supported Azure Identity source outside the application; no key, SAS token, or connection string is
embedded in Core. The plugin registers the adapter through `orbit-storage`'s shared dependency key.

The adapter configures Azure Storage's `ExponentialRetry` policy with randomized jitter. Retry
count and timing are bounded in `AzureBlobConfig`; retries apply only to failures the SDK classifies
as transient and can extend request latency. The provider SDK owns HTTP retry execution.

Uploads accept bytes or an async iterable and use the SDK's asynchronous block upload. Download
responses are streamed and must be closed with `async with` or `aclose()`. The adapter requests the
download with the ETag returned by its metadata lookup, so a concurrent update fails rather than
pairing new bytes with stale metadata. Azure container listing uses bounded page sizes and opaque
continuation tokens. Container provisioning, IAM/RBAC, versioning, soft-delete, retention,
redundancy, and encryption policy remain the application's or cloud operator's responsibility.

The adapter limits simultaneous uploads and open download streams with one shared transfer
semaphore. `max_block_size_bytes × max_concurrent_transfers × max_transfer_concurrency` is capped
at 64 MiB to bound SDK block buffering; caller-owned source chunks and downstream consumer buffers
are outside that budget. Close each download stream promptly so it releases its transfer slot.

Unit tests use an injected SDK surface to cover adapter behavior. An opt-in integration test
exercises a configured Azure Blob container with real credentials and network requests; see the
[development guide](../development/README.md) for setup. The test does not establish production
account policy or reliability. The [Azure async SDK guide](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blob-python-get-started)
describes async client ownership; the [SDK API](https://learn.microsoft.com/en-us/python/api/azure-storage-blob/azure.storage.blob.aio?view=azure-python)
documents asynchronous upload, list, and chunked download operations.

## Status

This package is alpha and its API may change. It supports Python 3.11 through 3.14. Licensed under
Apache-2.0.
