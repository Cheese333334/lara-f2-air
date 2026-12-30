# lara-f2-air

iPhone Air (iPhone18,4) adaptation patch for
[Ping-2o/lara-f2](https://github.com/Ping-2o/lara-f2) `v2.0.4-terminus`
(commit `57f0b45866ff6185b1c6e89478891823c79f0bcb`).

## Why

On iPhone Air / iOS 27.0.1 (24A446), lara-f2 v2.0.4-terminus runs the
exploit successfully through the signed remote profile, but the default
42-bit/MTE policy forces the ANE-direct bulk backend and skips the socket
carrier. Initialize System then panics with a kernel MTE tag-check fault
(expected tagged address `0xf6fffe210800cf08`, faulting
`0xf7fffe210800cf08`) during SBX post-exploit writes.

## Patch

- `iPhone18,4 + 24A446` defaults to the socket carrier (the signed Air
  profile carries complete socket/PTOV globals); explicit
  `-terminusdirect` / `-terminusbulk` still wins for diagnostics.
- SBX is refused on this target when the socket carrier is not active,
  instead of retrying the panicking ANE-direct write path.
- VFS/SBX log lines are written to the persistent log file synchronously,
  so a panic does not lose the last stage marker.

Offsets themselves come from lara-f2's signed remote profile service;
no offset table is added. Air offsets: see
[Cheese333334/terminus-iphone-air](https://github.com/Cheese333334/terminus-iphone-air).

## Build

GitHub Actions checks out the pinned upstream commit, applies
`patches/lara-f2-air.patch`, builds an unsigned arm64e IPA with Xcode,
and uploads it as an artifact. Re-sign/sideload to install.

Licenses follow upstream lara-f2 (AGPL-3.0) and its Terminus components
(GPL-3.0). Test only on hardware you own.
