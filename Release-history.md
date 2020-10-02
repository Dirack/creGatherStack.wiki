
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

## [v1.0.0-beta.1](https://github.com/Dirack/vfsa/releases/tag/v1.0-beta.1) (Beta) - 2020-09-12

### Added

- New usage example: Multi-layer model, in pull request [#42](https://github.com/Dirack/vfsa/issues/42) Resolve [#37](https://github.com/Dirack/vfsa/issues/37) [cf1568e](https://github.com/Dirack/vfsa/commit/cf1568e)

## Removed

- Remove pefInterpolation example Resolve [#45](https://github.com/Dirack/vfsa/issues/45) [c095796](c095796)

## Fixed

- Avoid CMP coordinate to get out of of model bounds correct bug [#38](https://github.com/Dirack/vfsa/issues/38) [3f6b469](3f6b469) [72ed7c1](72ed7c1)

- Avoid segmentation fault in sfvfsacrsnh, correct bug [#39](https://github.com/Dirack/vfsa/issues/39) [ed9043d](ed9043d)

## [v0.1.2-alpha.1](https://github.com/Dirack/vfsa/releases/tag/v0.1.2-alpha.1) (Development) - 2020-04-27

Test the Non-hyperbolic CRS stacking #26 d20c1c1994d96d51906de389c495276f6ceb0fe6

Test of the CRE stacking SConstruct #26 1a0e76511984e5720489822baa6ed5d8bf7c7641

## [v0.1.1-alpha.1](https://github.com/Dirack/vfsa/releases/tag/v0.1.2-alpha.1) (Development) - 2020-04-27

## [v0.1.0-alpha.1](https://github.com/Dirack/vfsa/releases/tag/v0.1.2-alpha.1) (Development) - 2020-03-03

Gaussian reflector Kirchoff modeling aff870d069c8e070d084cdbe8b047371b7aba0f5

repeat VFSA process more than once 14fcbdfda7693a0d1174b647d68ff167f584e947

Data cube interpolation to increase m sampling 8d9a44fe9e594983eb57c64000a5189b77fb3a40

Calculate CRE trajectory given RNIP and BETA sfcretrajec 8b54e9472f665733747826ccab13a6a66c616bdb

Build CRE Gather sfgetcregather 2872fddbbfc80b884875621293720bcc9f72b097

Build CRE traveltime curve sfgetcretimecurve da8b919068c3658c0aba25e93fb370bbc332af40

CRE stack and VFSA bug correction sfcrestack 5c4e63378f113441d582b53e838a964a9c8824dd

Bug alpha bounds in Mcretrajec.c 699f1695f1a3d5397bd5e30912b51c29f78de15d

Jupyter Notebook review, Kirchhoff modeling 40ac3513383059c3acf1d02846b791c08ef90eed

Scratch of reproducible paper for modeling step 494faf2cf91c2ec57607b81f73f6d2b8f2aa8d76


* v1.0-beta.1 (Beta - In progress)
  * Beta version.
  * Get zero offset CRS parameters RN, RNIP and BETA with [vfsa](https://github.com/Dirack/vfsa) programs.
  * Interpolate the data cube to increase sampling to allow CRE gathers building with Predictive Adaptive Error Filters (PEF).
  * Stacking process in the CRE Gather domain.
  * Correct bug in Mcrestack.c, definition of stack aperture with the _aperture_ input parameter and check if the aperture is minor than the number of offsets available (referenced in [issue#17](https://github.com/Dirack/creGatherInterpolation/issues/17))
  
* [v0.1-beta.1](https://github.com/Dirack/creGatherInterpolation/releases/tag/v0.1-beta.1) - (Instable)

