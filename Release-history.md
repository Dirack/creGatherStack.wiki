
## :warning: This page is in maintenance :warning:

## UNRELEASED - Contribute with the next version

## [v2.1](https://github.com/Dirack/vfsa/compare/v2.0...develop/2.1) - 2020-09-21

## RELEASED

## [v2.0](https://github.com/Dirack/vfsa/releases/tag/v2.0) (Stable) - 2020-09-21

### Added

- Travis CI test  [43a01fe](https://github.com/Dirack/vfsa/commit/43a01fe)
- Travis CI automatic test Resolve [#8](https://github.com/Dirack/vfsa/issues/8) [43a58c3](https://github.com/Dirack/vfsa/commit/43a58c3)
- Remove old recipes Resolve #43 (44d8eb9d97b811fea7748249ee7947003772587f)
- Define aperture=20 for sfgetcregather Resolve #49 (feb03c1ca3632d671400a0e6fb3047a5f4dd32f1)
- Merge pull request #50 from Dirack/hotfix/issue/49 405199d5e844e773b2572c23989b235f36e3bc68
- Merge pull request #51 from Dirack/feature/issue/44 35aa3c92767c9cc9a6731cd85b1410403b4302ca
- [TEST] Convert ARGUMENT.get(nhi) to int 6edd9ef88869bf6c9f20a6531dcc607adb252d77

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

