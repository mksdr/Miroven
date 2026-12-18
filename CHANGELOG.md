# Changelog

Future releases are generated from Conventional Commits.

## [1.3.3](https://github.com/mksdr/Miroven/compare/v1.3.2...v1.3.3) (2026-12-18)


### Bug Fixes

* **deps-dev:** patch Vite development server RCE ([#52](https://github.com/mksdr/Miroven/issues/52)) ([85d2337](https://github.com/mksdr/Miroven/commit/85d2337b032d7d3f918da8d51fd93600d4bcef43))

## [1.3.2](https://github.com/mksdr/Miroven/compare/v1.3.1...v1.3.2) (2026-11-19)


### Bug Fixes

* **vault:** cancel pending backup imports on reset ([#42](https://github.com/mksdr/Miroven/issues/42)) ([e5fceda](https://github.com/mksdr/Miroven/commit/e5fceda252eef26928523b0409e5b39b3e32d078))
* **vault:** clear recent searches on local reset ([#40](https://github.com/mksdr/Miroven/issues/40)) ([ab6fb3e](https://github.com/mksdr/Miroven/commit/ab6fb3e9c8bb0202a33040f892daec307f071c4d))
* **vault:** guard composer drafts across resets ([#44](https://github.com/mksdr/Miroven/issues/44)) ([1136f8e](https://github.com/mksdr/Miroven/commit/1136f8e4568feb5cfb8522cd647945d430075e14))
* **vault:** guard composer entry saves across resets ([#45](https://github.com/mksdr/Miroven/issues/45)) ([50e5d82](https://github.com/mksdr/Miroven/commit/50e5d82053484702c8c798a8840e601f68e27dd6))
* **vault:** guard recent searches across resets ([#43](https://github.com/mksdr/Miroven/issues/43)) ([d0b7cf7](https://github.com/mksdr/Miroven/commit/d0b7cf7175165a0e91b94046a8861f9abccf956b))

## [1.3.1](https://github.com/mksdr/Miroven/compare/v1.3.0...v1.3.1) (2026-11-14)


### Bug Fixes

* **licenses:** verify optional dependency license evidence ([#39](https://github.com/mksdr/Miroven/issues/39)) ([9d3278e](https://github.com/mksdr/Miroven/commit/9d3278e97e3e99727f42288f8aa1ad7487128877))
* Missing origin verification in `postMessage` handler ([#37](https://github.com/mksdr/Miroven/issues/37)) ([95dd71b](https://github.com/mksdr/Miroven/commit/95dd71ba3b11b5457deaac66239c7ff16ef34b90))

## [1.3.0](https://github.com/mksdr/Miroven/compare/v1.2.5...v1.3.0) (2026-11-14)


### Features

* **diagnostics:** capture privacy-safe reproduction activity ([#35](https://github.com/mksdr/Miroven/issues/35)) ([f37a7eb](https://github.com/mksdr/Miroven/commit/f37a7ebed544957c4193a70bf8965f9c2d0ca23a))

## [1.2.5](https://github.com/mksdr/Miroven/compare/v1.2.4...v1.2.5) (2026-11-08)


### Bug Fixes

* **deps:** patch Zod resource exhaustion vulnerability ([#33](https://github.com/mksdr/Miroven/issues/33)) ([05d3dd9](https://github.com/mksdr/Miroven/commit/05d3dd91bbcf82c8ceffa0d27ebd60afa3405475))
* **licenses:** rebuild HEIC codecs and ship source ([#32](https://github.com/mksdr/Miroven/issues/32)) ([4bd461b](https://github.com/mksdr/Miroven/commit/4bd461b52556bdf5472ebcf9573edca7ae29d1c0))


### Performance Improvements

* **web:** defer account loading and preserve safe PWA updates ([#28](https://github.com/mksdr/Miroven/issues/28)) ([c5c1f36](https://github.com/mksdr/Miroven/commit/c5c1f361023a67b90fdf2b18bd46fdffb1d03d43))

## [1.2.4](https://github.com/mksdr/Miroven/compare/v1.2.3...v1.2.4) (2026-10-30)


### Bug Fixes

* **backup:** authenticate manifests before restoring sync operations ([#24](https://github.com/mksdr/Miroven/issues/24)) ([62fcd92](https://github.com/mksdr/Miroven/commit/62fcd92a7ba6ee6c909eb48652b8512ae288c33d))
* **vault:** keep PIN-unlocked keys in document memory ([#25](https://github.com/mksdr/Miroven/issues/25)) ([4f3d349](https://github.com/mksdr/Miroven/commit/4f3d34968072530ce18504af42bb485475e0e342))

## [1.2.3](https://github.com/mksdr/Miroven/compare/v1.2.2...v1.2.3) (2026-10-24)


### Bug Fixes

* **backup:** reset sync cursor and bootstrap restored vaults ([#22](https://github.com/mksdr/Miroven/issues/22)) ([2cfb676](https://github.com/mksdr/Miroven/commit/2cfb67637b67179de0d7dc72a2da52d9e1788035))

## [1.2.2](https://github.com/mksdr/Miroven/compare/v1.2.1...v1.2.2) (2026-10-24)


### Bug Fixes

* **vault:** preserve PIN and recovery key consistency ([#20](https://github.com/mksdr/Miroven/issues/20)) ([5ddc6c7](https://github.com/mksdr/Miroven/commit/5ddc6c78f04749c9dd2f529ebb6b35a1e247e6c0))

## [1.2.1](https://github.com/mksdr/Miroven/compare/v1.2.0...v1.2.1) (2026-10-24)


### Bug Fixes

* **ci:** build web export before integration Playwright run ([a09e259](https://github.com/mksdr/Miroven/commit/a09e2594dcd18f721fea57689e1aa8c41307aaef))
* **diagnostics:** count entries using current photo format ([#17](https://github.com/mksdr/Miroven/issues/17)) ([cbe8f62](https://github.com/mksdr/Miroven/commit/cbe8f628e62e42af2b56311b780e53b2f9567982))
* keep generated CSP within Cloudflare Pages limits ([bf9e641](https://github.com/mksdr/Miroven/commit/bf9e641e488a3651600b1a53d476474309d7ec48))
* test CSP extraction independently of build output ([c2dcf81](https://github.com/mksdr/Miroven/commit/c2dcf81ae05d91c608277d89b666b62a29af71d1))

## 1.2.0 (before automation)

Historical tag: [v1.2.0](https://github.com/mksdr/Miroven/tree/v1.2.0).
This entry records the existing version; it does not reconstruct historical release notes.
