# THIS PAGE IS OUT OF DATE IT NEEDS UPDATED!!

# Build Flags
* `PAASS_BUILD_ACQ=ON` - Build and install the Acquisition software. Turns off automatically if requirements are not met
* `PAASS_BUILD_SCAN_UTILTIES=ON` - Builds programs in `Analysis/Utitlies`, useful to get scope
* `PAASS_BUILD_SETUP=OFF` - Builds Legacy configuration programs from PixieSuite 
* `PAASS_BUILD_SHARED_LIBS=ON` - Builds the scan code shared libraries.
* `PAASS_BUILD_TESTS=OFF` - Builds unittests for the software. Requires [UnitTest++](https://github.com/unittest-cpp/unittest-cpp)
* `PAASS_BUILD_UTKSCAN=OFF` - Builds the [utkscan](Quick-Start-UTKScan).
* `PAASS_BUILD_SKELETON=OFF` - Builds the scan code skeleton.

# Use Flags
* `PAASS_USE_DAMM=ON` - Enables DAMM
* `PAASS_USE_ROOT=ON` - Enables [ROOT](https://root.cern.ch/)
* `PAASS_USE_HRIBF=OFF` - Enables the software to work with HRIBF DAQ software

# UTKScan Flags
**Warning:** These are legacy flags and may not have the intended results if enabled!!
* `PAASS_UTKSCAN_GAMMA_GATES=OFF` - Adds flags for the GeProcessor to process gamma gates for analysis. 
* `PAASS_UTKSCAN_ONLINE=OFF` - This will create a much quieter scan code.
* `PAASS_UTKSCAN_TREE_DEBUG=OFF` - This will enable verbose debugging for the TreeCorrelator. 
* `PAASS_UTKSCAN_VERBOSE=OFF` - Makes the scan more verbose.

# CMake Flags
* `CMAKE_INSTALL_PREFIX=/path/to/install/dir` - Sets a custom install path. Default path is `/path/to/paass/install`

# Advanced Flags
* `USE_NCURSES=ON` - Enable ncurses for UI. **Note** Using with `USE_NCURSES=OFF` has not been tested.

# Example Usage
```cmake
cmake /path/to/paass -DUSE_ROOT=OFF -DCMAKE_INSTALL_PREFIX=/opt/paass
```
# CMake GUI
A nice user interface is provided with the ccmake utility.
```
ccmake /path/to/paass
```

[![Analytics](https://beaconimagepaass.appspot.com/UA-116276466-2/wiki/cmake/flags?pixel)](https://github.com/spaulaus/ga-beacon)