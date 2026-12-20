# Public-release redaction notes

This directory is a public copy of a research package. It is not the original private working tree.

## Removed or replaced

- Local workstation paths, profile/home names, internal workspace labels and automation/review-workflow references.
- Private review correspondence, per-file origin-mapping manifests and the original private archive names.
- Device model/GPU labels and USB bus locations in hardware logs; these are replaced with neutral tokens. Protocol fields, RAM addresses, operation ordering and log timestamps are retained.
- Person-related labels in log copies are made generic (for example "manual input" and "observer"); the Android UI strings in the application source are unchanged because the source and APK are bound by their verification hashes.
- All non-pixel JPEG metadata from the two photos, including EXIF/XMP/MPF and the old embedded Display P3 color profile. The decoded RGB samples are unchanged; images were decoded and visually checked afterward. Colors may appear slightly different in viewers that assume sRGB.

## Preserved

- Java application sources and the 0.13.9 APK bytes, as recorded in the verification files. Build and host-test entry points received portability-only edits; this is called out in the source folders.
- Protocol values, RAM addresses, function offsets, hashes, counts, operation order and the timing information needed to interpret the logs.
- Required third-party attribution, including public project names and URLs.
- The locally generated test-signing certificate subject (CN "GT8 Monitor Local Test"), which contains no personal identity and is required to keep the APK signature verifiable.

## Explicitly not included

Full Nikon firmware, private signing keys or keystores, build caches, original phone logs, chat screenshots, or private review documents.

## Checks applied

- Text scan across the repository for e-mail addresses, absolute local paths, internal workspace names, IP addresses, private-key headers, and removed workflow terms.
- SHA-256 checks that the APK and Java source files match their verification records.
- Image decode and RGB checks before/after metadata removal.
- Fresh file checksums are generated over this public tree in CHECKSUMS.sha256; they are release checksums, not a claim of byte identity with the private archive.
