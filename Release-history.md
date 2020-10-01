
## :warning: This page is in maintenance :warning:










## UNRELEASED - Contribute with the next version

## [v1.1.2](https://github.com/Dirack/vfsa/compare/v1.1.1...develop/1.1.2) - 2020-04-27

### Added

- This changelog file.
- Badges from shields.io of the Madagascar version and of this package release version [73693ed](https://github.com/Dirack/vfsa/commit/73693ed)
- Reproducible paper explaining Kirchoff modeling Resolve [#13](https://github.com/Dirack/vfsa/issues/13) [a27f1b0](https://github.com/Dirack/vfsa/commit/a27f1b0)

## RELEASED

## [v1.1.1](https://github.com/Dirack/vfsa/releases/tag/v1.1.1) (Stable) - 2020-02-24

### Added

- Test vfsa with a multi-layer model Resolve [#6](https://github.com/Dirack/vfsa/issues/6) [9a4cf4b](https://github.com/Dirack/vfsa/commit/9a4cf4b)
- Travis CI automatic test Resolve [#8](https://github.com/Dirack/vfsa/issues/8) [43a58c3](https://github.com/Dirack/vfsa/commit/43a58c3)
- Configure Dockerfile to build new version package [64f2bac](https://github.com/Dirack/vfsa/commit/64f2bac)

## [v1.0.0](https://github.com/Dirack/vfsa/releases/tag/v1.0) (Stable) - 2020-02-25

### Added

- Usage example of sfvfsacrsnh and sfnhcrssurf [d56f81b](https://github.com/Dirack/vfsa/commit/d56f81b)
- Add programs sfvfsacrsnh and sfnhcrssurf [4143d34](https://github.com/Dirack/vfsa/commit/4143d34)
- Added to the [Madasgacar package](https://github.com/ahay/src/tree/master/user/dirack)

* v1.0-beta.1 (Beta - In progress)
  * Beta version.
  * Get zero offset CRS parameters RN, RNIP and BETA with [vfsa](https://github.com/Dirack/vfsa) programs.
  * Interpolate the data cube to increase sampling to allow CRE gathers building with Predictive Adaptive Error Filters (PEF).
  * Stacking process in the CRE Gather domain.
  * Correct bug in Mcrestack.c, definition of stack aperture with the _aperture_ input parameter and check if the aperture is minor than the number of offsets available (referenced in [issue#17](https://github.com/Dirack/creGatherInterpolation/issues/17))
  
* [v0.1-beta.1](https://github.com/Dirack/creGatherInterpolation/releases/tag/v0.1-beta.1) - (Instable)

