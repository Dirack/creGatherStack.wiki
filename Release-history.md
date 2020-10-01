
## :warning: This page is in maintenance :warning:

![Under maintenance](https://existentialist-addi.000webhostapp.com/maintenance.jpeg)

## :warning: This page is in maintenance :warning:


***


## UNRELEASED - Contribute with the next version

## [v2.1](https://github.com/Dirack/vfsa/compare/v2.0...develop/2.1) - 2020-09-21

## RELEASED

## [v2.0](https://github.com/Dirack/vfsa/releases/tag/v2.0) (Stable) - 2020-09-21

### Added

- Travis CI test  [43a01fe](https://github.com/Dirack/vfsa/commit/43a01fe)
- Travis CI automatic test Resolve [#8](https://github.com/Dirack/vfsa/issues/8) [43a58c3](https://github.com/Dirack/vfsa/commit/43a58c3)
- Establish kimodel.py and pefInterpolation.py as dependencies Resolve [#43](https://github.com/Dirack/vfsa/issues/43) [44d8eb9](https://github.com/Dirack/vfsa/commit/44d8eb9)
- Define aperture=20 for sfgetcregather and correct bug Resolve [#49](https://github.com/Dirack/vfsa/issues/49) [feb03c1](https://github.com/Dirack/vfsa/commit/feb03c1) [405199d](https://github.com/Dirack/vfsa/commit/405199d)
- Use explicit dependency to avoid building errors Resolve [#44](https://github.com/Dirack/vfsa/issues/44) [35aa3c9](https://github.com/Dirack/vfsa/commit/35aa3c9)
- Allow experiments SConstructs to receive parameters from the command line [6edd9ef](https://github.com/Dirack/vfsa/commit/6edd9ef)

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

