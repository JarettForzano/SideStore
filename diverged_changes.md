# Personal build history

| Date (UTC) | Files | Reason |
| --- | --- | --- |
| 2026-12-28 | `Dependencies/SideSign`, `.github/workflows/manual.yml` | Pin the [sign-in request fix](https://github.com/JarettForzano/SideSign/commit/5e2096efa82168178815a47e2ab5d57d93671b5b) and regression tests for environment mismatch diagnostics. Keep the existing bundle identifier and user settings. |
| 2026-12-28 | `SideStore/Core/Anisette/AnisetteConfigManager.swift` | Adopt the 503 compatibility change from [SideStore #1809](https://github.com/SideStore/SideStore/pull/1809) at `81d13381164e20f5a98f51abb03e07cacd604b64`. Omit logging of client metadata. Preserve upstream provider selection, pairing and retry behavior. |
| 2026-12-28 | `.gitmodules`, `Dependencies/SideSign` | Pin [the personal SideSign fork](https://github.com/JarettForzano/SideSign/commit/7417e88a46ae458b02aedf46d315e65be7c70277) to include [SideSign #15](https://github.com/SideStore/SideSign/pull/15) for the separate -20970 sign-in issue. |
| 2026-12-28 | `.github/workflows/{alpha,attach_build_products,nightly,pr,stable,triage,manual}.yml`, `diverged_changes.md` | Replace inherited automation with one manual build that records the source and IPA digest. Use synthetic tests only. Actual sign-in and refresh must be verified on the device. |
| 2026-12-28 | `.github/workflows/manual.yml` | Use the standard macOS 26 runner with Xcode 26.6 after the Xcode 27 job stayed unassigned. Compare all Swift dependency pins independently of lockfile formatting. |
