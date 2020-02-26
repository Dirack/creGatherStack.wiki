# Welcome to the creGatherInterpolation wiki!

![CRE stacked section](https://github.com/Dirack/creGatherInterpolation/blob/master/images/hugeStackedSection.jpeg)

The image above is a brute CRE stacked section obtained after CRE Gather Stacking workflow. CRE gahters
are used to build the stacked section without _a priori_ knowledge of the macrovelocity model and without
previous velocity analisys. And the can be used in inversion algorithms in order to obtain the velocity
model, that can include vary laterally.

To build a CRE gather, someone should follow the steps bellow:

- Get Zero offset CRS parameters (RN, RNIP and BETA): We developed a program that can get those CRS parameters
from the seismic data cube using Very Fast Simulated Aneeling (VFSA) Global optimization. This program is 
available in the Madagascar seismic processing package. 
([To know more about vfsa](https://github.com/Dirack/vfsa#vfsa))

### Releases

- [v1.0](https://github.com/Dirack/creGatherInterpolation) (Beta - In progress)

### Contribute with the next version

* [v1.0](https://github.com/Dirack/creGatherInterpolation) (Beta - In progress)

### Dependencies

* The creGatherInterpolation programs are designed for the Madagascar
seismic processing package. In order to use them, you should install the actual
[Madagascar stable version](http://www.ahay.org/wiki/Installation).

### Installation

* Follow the steps in the
[Installation](https://github.com/Dirack/creGatherInterpolation#installation) section of
our README to add the programs in the current version of your Madagascar package.