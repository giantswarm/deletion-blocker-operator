# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- Move the k8s modules back to v0.37.4. `controller-runtime` v0.25.3 does not build with v0.38.0.
- The `helm.sh/chart` label is valid for long chart versions: the 63-character cut trims the whole trailing run of `-`, `.` and `_`.
- Bump `golang.org/x/net` to v0.60.0 to fix GO-2026-6603, GO-2026-6610, GO-2026-6611, GO-2026-6612 and GO-2026-6617.

### Added

- Local-only integration tests, run with `make test-integration`. They exercise the
  reconciler against a real API server started by envtest. The `integration` build
  tag keeps them out of CI.

### Changed

- Remove superfluous build steps from the Dockerfile.
- Add a Dockerfile for local development and testing.
- chore(deps): update go toolchain directive to v1.26.5
- Run integration tests in CI.
- Update architect to v10.12.0 (giantswarm/deletion-blocker-operator#309)
- Update architect to v10.12.2 (giantswarm/deletion-blocker-operator#311)
- Update architect to v10.14.10 (giantswarm/deletion-blocker-operator#316)
- Update architect to v10.14.18 (giantswarm/deletion-blocker-operator#318)
- Update architect to v10.16.7 (giantswarm/deletion-blocker-operator#323)
- Update architect to v10.17.2 (giantswarm/deletion-blocker-operator#328)

## [0.7.0] - 2026-05-22

### Changed

- Update golang docker tag to v1.26.3.
- Update go toolchain directive to v1.26.3.
- Update module k8s.io/apimachinery to v0.36.1.
- Update module k8s.io/client-go to v0.36.1.
- Update module sigs.k8s.io/controller-runtime to v0.24.1.

## [0.6.2] - 2026-02-17

### Chanaged

- Calculate image tag from appVersion field.
- Switch labels to opencontainers format.

## [0.6.1] - 2026-01-30

### Changed
- Build with up-to-date pipelines.
- Migrate to App Build Suite (ABS).

## [0.6.0] - 2025-10-08

### Removed

- Remove code that took care of removing finalizer from CAPA CRs.

## [0.5.0] - 2025-10-07

### Changed

- Remove finalizer from reconciled CAPA CRs.

## [0.4.0] - 2025-10-01

### Changed

- Change container image registry in Makefile to `gsoci.azurecr.io`
- Use static `finalizer` instead of creating a dynamic `finalizer` based on the rule contents.

## [0.3.1] - 2024-11-07

### Changed

- Disable logger development mode to avoid panicking

## [0.3.0] - 2024-07-25

### Changed

- Bug: bump protobuf module to avoid CVE-2024-24786.
- Update renovate to json5 config.
- Upgrade `k8s.io/client-go` and `k8s.io/apimachinery` from `0.27.2` to `0.29.2`
- Upgrade `sigs.k8s.io/controller-runtime` from `0.15.1` to `0.17.3`

## [0.2.0] - 2024-01-17

### Changed

- Configure `gsoci.azurecr.io` as the default container image registry.
- Add switch to PSPs for 1.25.

## [0.1.4] - 2023-08-24

### Changed

- Push to Vsphere and Cloud Director app collection. Don't push to Openstack app collection.
- Re-ignore CVE-2020-8561
- Add ignore for CVE-2023-29401
- Fix security issues reported by kyverno policies.

## [0.1.3] - 2023-03-16

### Added

- Add the use of the runtime/default seccomp profile

### Changed

- Allow required volume types in PSP

## [0.1.2] - 2022-08-05

## [0.1.1] - 2022-06-28

### Added

- Push to GCP app collection

## [0.1.0] - 2022-06-27

### Added

- Project initilization.

[Unreleased]: https://github.com/giantswarm/deletion-blocker-operator/compare/v0.7.0...HEAD
[0.7.0]: https://github.com/giantswarm/deletion-blocker-operator/compare/v0.6.2...v0.7.0
[0.6.2]: https://github.com/giantswarm/deletion-blocker-operator/compare/v0.6.1...v0.6.2
[0.6.1]: https://github.com/giantswarm/deletion-blocker-operator/compare/v0.6.0...v0.6.1
[0.6.0]: https://github.com/giantswarm/deletion-blocker-operator/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/giantswarm/deletion-blocker-operator/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/giantswarm/deletion-blocker-operator/compare/v0.3.1...v0.4.0
[0.3.1]: https://github.com/giantswarm/deletion-blocker-operator/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/giantswarm/deletion-blocker-operator/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/giantswarm/deletion-blocker-operator/compare/v0.1.4...v0.2.0
[0.1.4]: https://github.com/giantswarm/deletion-blocker-operator/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/giantswarm/deletion-blocker-operator/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/giantswarm/deletion-blocker-operator/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/giantswarm/deletion-blocker-operator/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/giantswarm/deletion-blocker-operator/releases/tag/v0.1.0
