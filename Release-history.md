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

- Remove pefInterpolation example Resolve [#45](https://github.com/Dirack/vfsa/issues/45) [c095796](https://github.com/Dirack/vfsa/commit/c095796)

## Fixed

- Avoid CMP coordinate to get out of of model bounds correct bug [#38](https://github.com/Dirack/vfsa/issues/38) [3f6b469](https://github.com/Dirack/vfsa/commit/3f6b469) [72ed7c1](72ed7c1)

- Avoid segmentation fault in sfvfsacrsnh, correct bug [#39](https://github.com/Dirack/vfsa/issues/39) [ed9043d](https://github.com/Dirack/vfsa/commit/ed9043d)

## [v0.1.2-alpha.1](https://github.com/Dirack/vfsa/releases/tag/v0.1.2-alpha.1) (Development) - 2020-04-27

Test the Non-hyperbolic CRS stacking [#26](https://github.com/Dirack/vfsa/issues/26) [](https://github.com/Dirack/vfsa/commit/d20c1c1994d96d51906de389c495276f6ceb0fe6)

Test of the CRE stacking SConstruct #26 [](https://github.com/Dirack/vfsa/commit/1a0e76511984e5720489822baa6ed5d8bf7c7641)

Delete useless examples Resolve [#34](https://github.com/Dirack/vfsa/issues/34) [](https://github.com/Dirack/vfsa/commit/0fe314e801fcbab167287046be62de61398b2e95)

## [v0.1.1-alpha.1](https://github.com/Dirack/vfsa/releases/tag/v0.1.2-alpha.1) (Development) - 2020-04-27

Resolve test on issue [#3](https://github.com/Dirack/vfsa/issues/3) [](https://github.com/Dirack/vfsa/commit/4ad17bb6abe3980572a3c42003a5ee1d19403459)

Recipes Interpolation process done twice [#9](https://github.com/Dirack/vfsa/issues/9) [](https://github.com/Dirack/vfsa/commit/73a38c0d9565744e28e9f4de99646ac7c907265e)

Remove vfsa programs from package Resolve [#22](https://github.com/Dirack/vfsa/issues/22) [](https://github.com/Dirack/vfsa/commit/d2f9ddf8aef76df72ecf5d217564019a656290e2)

## [v0.1.0-alpha.1](https://github.com/Dirack/vfsa/releases/tag/v0.1.2-alpha.1) (Development) - 2020-03-03

## Added

- Gaussian reflector Kirchoff modeling [aff870d](https://github.com/Dirack/vfsa/commit/aff870d)

- zero offset CRS parameters optimization with VFSA [14fcbdf](https://github.com/Dirack/vfsa/commit/14fcbdf)

- PEF interpolation of the data cube to increase CMP sampling [8d9a44f](https://github.com/Dirack/vfsa/commit/8d9a44f)

- Program _sfcretrajec_ to calculate CRE trajectory for RNIP and BETA [8b54e94](https://github.com/Dirack/vfsa/commit/8b54e94)

- Program _sfgetcregather_ to build the CRE Gather [2872fdd](https://github.com/Dirack/vfsa/commit/2872fdd)

- Program _sfgetcretimecurve_ to build the CRE traveltime curve [da8b919](https://github.com/Dirack/vfsa/commit/da8b919)

- Program _sfcrestack_ to CRE stacking [5c4e633](https://github.com/Dirack/vfsa/commit/5c4e633)

- Jupyter Notebook of the Kirchhoff modeling step [40ac351](https://github.com/Dirack/vfsa/commit/40ac351)

- Scratch of a reproducible paper for modeling step [494faf2](https://github.com/Dirack/vfsa/commit/494faf2)

## Fixed

- Correct bug in alpha parameter bounds in the program Mcretrajec.c [699f169](https://github.com/Dirack/vfsa/commit/699f169)