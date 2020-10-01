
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

- New usage example: Multi-layer model Merge pull request #42 from Dirack/feature/issue/37 cf1568e14438846cd7ba64c3bc3ca448f2a2c178

## Removed

- Remove pefInterpolation example #45 c09579656af28be39c87a057aa523fec1e5358fe

## Fixed

- Merge branch 'hotfix/issue/38' into feature/issue/37 To avoid CMP coordinate to get out of of model bounds, stack only 108
CMPs 3f6b469cb41f4628b983d70445f7deda7eb08444

Put zeroed traces in the CRE gather when out of bounds Resolve #38 72ed7c1a063bb890b41f0265a2a3adec5f49bfff
Stores the maximum CMP coordinate of the model in a variable mMax in
the program 'MgetcreGather.c' and check if the CMP coordinate is out
of the bounds of the model. Put zero values in the sample of this
trace.

Correct bug referenced in issue #39 ed9043db5c266570887b628ad52c51c027ea168f

* v1.0-beta.1 (Beta - In progress)
  * Beta version.
  * Get zero offset CRS parameters RN, RNIP and BETA with [vfsa](https://github.com/Dirack/vfsa) programs.
  * Interpolate the data cube to increase sampling to allow CRE gathers building with Predictive Adaptive Error Filters (PEF).
  * Stacking process in the CRE Gather domain.
  * Correct bug in Mcrestack.c, definition of stack aperture with the _aperture_ input parameter and check if the aperture is minor than the number of offsets available (referenced in [issue#17](https://github.com/Dirack/creGatherInterpolation/issues/17))
  
* [v0.1-beta.1](https://github.com/Dirack/creGatherInterpolation/releases/tag/v0.1-beta.1) - (Instable)

