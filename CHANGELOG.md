# Changelog

## Unreleased

No user-facing changes since `2.3.0`.

## 2.3.0

### Added

- `temporaryUrl()` now works with a Microsoft Entra ID token credential by signing a user delegation SAS, valid for at most 7 days less 5 minutes. The adapter requests a user delegation key on first use and reuses it. The container client must use the storage account endpoint, not a custom domain.

### Changed

- Requires `azure-oss/storage-blob` `^2.4`.
- `copy()` and `move()` now copy server-side when the container client uses a Microsoft Entra ID token credential, instead of downloading the blob and uploading it again.

## 2.2.2

### Fixed

- Fixed the README logo so it renders on Packagist.

## 2.2.1

### Changed

- Flysystem exceptions raised by the adapter now carry a reason. Where the underlying failure is a `BlobStorageException`, the reason is prefixed with the Azure error code (for example `BlobNotFound`), so callers can distinguish a missing blob from an authorization or throttling failure without unwrapping `getPrevious()`.

## 2.2.0

### Changed

- Blob listings now tolerate entries without a last-modified timestamp, as returned for uncommitted blobs.
- The package now requires `azure-oss/storage-blob:^2.2`.

## 2.1.0

### Added

- Added ETag- and lease-aware writes through the `conditions` write option.
