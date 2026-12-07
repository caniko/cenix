# FOSS release

License: Apache-2.0. Docs: CC-BY-4.0. See `LICENSE`, `LICENSES/`, `REUSE.toml`.

## Gates

```bash
scripts/check-foss.sh
scripts/check-licenses.sh
scripts/generate-sbom.sh
```

No `INTERNET`, no `QUERY_ALL_PACKAGES`, no WebView, no Play services.

## F-Droid

Metadata: `metadata/com.caniko.cenix.yml` and `fastlane/metadata/android/en-US/`.
v0.2.0 targets the official repository. GitHub CI builds the release commit;
F-Droid independently rebuilds the `v0.2.0` tag (NDK 29, build-tools 35.0.0,
cargo-ndk native libs) and verifies it before publication.
The metadata is an unvalidated draft, not a publication record. Before submission,
complete the Rust/cargo-ndk toolchain setup, signing identity, and reproducible-binary URL.
Independent F-Droid reproducibility remains unproven: run `fdroid lint` / `fdroid build` against the tag
and record verification before claiming reproducible F-Droid publication.

## Reproducibility

`scripts/compare-release-apks.sh` builds twice and writes `dist/reproducibility.txt`.
Claim byte-identical APKs only if that file reports a match.

GitHub `host.yml` keeps host reports even on failure. Only after the gates pass
does it keep the unsigned APK, SBOM, license report, and reproducibility record.
Artifact names include the source SHA and run attempt. The emulator job runs on
an ephemeral GitHub-hosted Ubuntu 24.04 runner only on default-branch pushes and
never runs PR code. Neither job has signing secrets or write permissions.

Release evidence still required: an actual GitHub run/artifact for the release source,
F-Droid lint/build and independent rebuild verification, protected signing with the intended
certificate, and signed ARM64 GrapheneOS install/HOME/reboot/upgrade checks in both navigation
modes. Local unit tests and lint do not substitute for these release gates. Pass these gates before creating
the release tag or publishing the draft as a finished release.

## Emulator image

`nix develop .#emulator` still uses the non-FOSS `google_apis` x86_64 image.
`.#emulator-aosp` tries `systemImageTypes = ["default"]`. If the image is missing, document that; don't call `google_apis` FOSS.
