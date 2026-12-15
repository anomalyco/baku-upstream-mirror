# Baku upstream dependency mirror

[Release v5.3.0-usd26.08](https://github.com/anomalyco/baku-upstream-mirror/releases/tag/v5.3.0-usd26.08) contains the upstream Blender 5.3.0 and OpenUSD 26.08 inputs used by [Baku](https://github.com/anomalyco/baku). The seven archives are release assets, not Git or Git LFS objects. Downloads need no credentials.

## Provenance

| File | Upstream | Commit |
| --- | --- | --- |
| `blender.tar.zst` | [Blender v5.3.0](https://projects.blender.org/blender/blender/src/tag/v5.3.0) | `02f0899d78e374b63e7181d9061e1f7ab03419cc` |
| `linux_x64.tar.zst` | [lib/linux_x64](https://projects.blender.org/blender/lib-linux_x64) | `e92f1a54a92c774fbeb0cf51c4652bc510d9a50a` |
| `macos_arm64.tar.zst` | [lib/macos_arm64](https://projects.blender.org/blender/lib-macos_arm64) | `15fb54980d88e6e1a19ae050faf5fbbd1db6364c` |
| `windows_x64.tar.zst` | [lib/windows_x64](https://projects.blender.org/blender/lib-windows_x64) | `4d0478217fd7f53e785cdbac95de8f726f35cd55` |
| `usd-v26.08.tar.gz` | [OpenUSD v26.08](https://github.com/PixarAnimationStudios/OpenUSD/releases/tag/v26.08) | `ee47c679abde5b467a7b6a41f3b2285564a4222e` |
| `blender-5.3.0-linux-x64.tar.xz` | [Official Linux build](https://download.blender.org/release/Blender5.3/blender-5.3.0-linux-x64.tar.xz), for Cycles kernels | Blender v5.3.0 |
| `blender-5.3.0-windows-x64.zip` | [Official Windows build](https://download.blender.org/release/Blender5.3/blender-5.3.0-windows-x64.zip), for Cycles kernels | Blender v5.3.0 |

The four `.tar.zst` archives are unpatched snapshots of tracked files. The platform commits are the gitlinks in the Blender source commit. Each Git object and each materialized LFS file (SHA-256 and size) was verified before packing. Git metadata and nested submodule contents are omitted; extract a platform archive into `lib/<platform>` within the Blender source tree. File modes and symlinks are preserved. The other three archives are byte-for-byte upstream downloads.

## Verify and update

Download the release assets, then run `sha256sum -c SHA256SUMS` (macOS: `shasum -a 256 -c SHA256SUMS`). Baku pins the hashes in its own build scripts and checks them before extraction.

For a version bump, resolve the new source tags and Blender gitlinks, verify the LFS payloads and distributor checksums, then publish a **new** tag with the archives and matching checksum file. Update Baku's release URL and digest pins together. Do not replace published assets.

To use an R2 replica, copy the exact release assets under the same filenames to a versioned prefix, verify them against `SHA256SUMS`, and set `BAKU_MIRROR_BASE` to that prefix's HTTPS URL. The build uses only the selected mirror.

## Licenses

Upstream licenses and notices apply. [Blender](https://www.blender.org/about/license/) as a whole is licensed under GNU GPL v3; individual source files and bundled libraries carry their respective licenses. The corresponding Blender source snapshot is provided alongside the official distributions. See Blender's `COPYING`, `doc/license/`, the distributions' `license/` directories, and individual third-party notices. [OpenUSD](https://github.com/PixarAnimationStudios/OpenUSD/blob/v26.08/LICENSE.txt) is licensed under the Tomorrow Open Source Technology License 1.0, with separate notices for included third-party code.
