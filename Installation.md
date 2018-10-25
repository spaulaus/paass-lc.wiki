# Introduction [![Analytics](https://beaconimagepaass.appspot.com/UA-116276466-2/wiki/installation?pixel)](https://github.com/spaulaus/ga-beacon)
The following page provides information about how to install PAASS-LC on a new system. This guide will cover installation 
of the PLX and XIA APIs and PAASS-LC. If issues are encountered that are not explained here see [Installation Troubleshooting](Troubleshooting-Installation).

# Table of Contents
* [Third Party Package Configuration](#third-party-package-configuration)
    * [Required Packages](#required-packages)
    * [Highly Recommended Packages](#highly-recommended-packages)
* [PLX SDK](#plx-sdk)
    * [Load / Unload the PLX Driver](#load--unload-the-plx-driver)
    * [Startup Service](#startup-service)
* [XIA Pixie16 API](#xia-pixie-16-api)
* [PAASS-LC](#paass-lc)

# Before we start
The following commands expect to be in the super user environment. Start by typing the following command to log in as 
the root user.
```bash
su
```

***
# Third-Party Package Configuration
PAASS-LC has depends on a number of third party packages. For the standard packages available in most package manager the 
details are outlined below. The [PLX](#plx-api) and [XIA Pixe16](#xia-pixie16-api) APIs, will be discussed later. For 
more details about the specific packages read about [third party packages](Third-Party-Packages). These packages can be 
installed with any of the package managers (`apt-get`, `yum`, `dnf`, ...). We have used `yum` in the example below as it
 is the default manager in CentOS 7.

## Required Packages
Some standard packages that are not installed by default but that are required include the following:
* [gcc](https://gcc.gnu.org/)
* [gcc-c++](https://gcc.gnu.org/)
* kernel-devel
* [git](https://git-scm.com/)
* [cmake](https://cmake.org/)
* [ncurses-devel](https://www.gnu.org/software/ncurses/ncurses.html)
* [root](Third-Party-Packages#cern-root)
* [gsl-devel](https://www.gnu.org/software/gsl/)

You can install all of the required packages at once with the following command:
```bash
yum install gcc gcc-c++ kernel-devel git cmake ncurses-devel gsl-devel gsl libroot*
```

## Highly Recommended Packages
These are packages that are not explicitly necessary to build and run PAASS-LC, but provided a significant reduction in 
difficulty or provide enhanced features.
* [ccmake](Third-Party-Packages#cmake-curses-interface-ccmake)
* [environment-modules](Third-Party-Packages#environment-modules-environment-modules)

You can install all of the required packages at once with the following command:
```bash
yum install git ccmake root root-physics root-multiproc environment-modules
```

**Note:** It's recommended that you install ROOT from source. Standard packages may not have all the necessary 
dependencies.

***
# PLX SDK
The Pixie16 system makes use of PLX 9054 chips for communication. A driver and SDK need to be built and installed for 
PAASS-LC implementation. We recommend PLX version 7.1.0. 

## Build the API
### Step 1 - Setup your environment
```bash
mkdir -p /opt/plx
cd /opt/plx/
git clone https://github.com/spaulaus/plx-api.git
ln -s plx-api current
```
### Step 2 - Compile the API Library
We then need to compile the API.
```bash
cd plx-api
export PLX_SDK_DIR=$PWD
make all
```
### Step 3 - Add the PLX_SDK_DIR to your environment
This step should **NOT** be done as super user, but as the user that you will be taking data with. 
```bash
echo "export PLX_SDK_DIR=/opt/plx/current/PlxSdk" >> ${HOME}/.bashrc
```

## Build the Driver
### Step 1 - Build
Pixie-16 uses the PLX 9054 Chip Set. 
```bash
cd Driver
./builddriver 9054
```

## Load / Unload the PLX Driver
### Startup Service
**Note:** Be aware that the crate needs to be connected to the computer and powered on prior to booting the computer to 
guarantee proper communication.

#### plx.service installation  
```bash
cd /etc/systemd/system
wget https://raw.githubusercontent.com/spaulaus/paass-laughing-conqueror/master/Share/plx/systemd/plx.service
systemctl enable plx
systemctl start plx
```

**Note:** If you did not use [spaulaus/xia-api](https://github.com/spaulaus/plx-api.git) then you need to add a [hashpling](https://en.wikipedia.org/wiki/Shebang_(Unix)) to the top of `Plx_load/unload`. The hashpling tells systemd that we want to run the scripts using bash. Without the hashplings plx.service will fail to load. The hashpling for these files will be `#!/bin/bash`. 

### Manually Load the driver
We recommend loading the driver automatically at boot. See [startup service](#startup-service) for details. The command to run is 
```bash
/opt/plx/current/PlxSdk/Bin/Plx_load 9054
```
***
# XIA Pixie-16 API
The XIA distributes the Pixie16 API software [here](https://support.xia.com/default.asp?W372). We maintain our own distribution of the software at [spaulaus/xia-api](https://github.com/spaulaus/xia-api). Our distribution is based on the official XIA release. We updated the package to use CMake as a build platform instead of make.

## Step 1 - Obtain the source code
```bash
cd ${HOME}
git clone https://github.com/spaulaus/xia-api.git
cd xia-api
mkdir build
cd build
cmake ../ -DCMAKE_INSTALL_PREFIX=/opt/
make install -j4
```
After completing step 1, `/opt/xia` should have the following structure:
- **/opt/**
  - **xia/**
    - **api/** - API Libraries
    - **include/** - API includes
    - **share/**
      - **pxisys/** - pxisys*.ini files
      - **slotdef** - The module slot definition file
    - **firmwares/**
      - README.md

## Step 2 - Install your firmware
The firmware is packaged in a gzipped tarball (extension tgz). The name has the following format: `YYYY-MM-DD-BBbMMMm-*.tgz`. YYYY is the year, MM is the month, and DD is the date of release. BB and MMM signify the module's bit resolution and frequency respectively. Finally, the wild card (*) is a description of the feature set in that firmware version, for example vandle or general. For example, `2016-04-11-14b250m-general.tgz`.

```bash
cd /opt/xia/firmwares
cp <path to firmware tarball>/*-*-*-*b*m-*.tgz .
tar xzf *-*-*-*b*m-*.tgz
cd *-*-*-*b*m-* 
rm -rf software test
```
We remove the software and test directories. These are redundant API files. 

***
# PAASS-LC
## Step 1 - Clone the repository
Clone the repository and store it in `/root/paass-lc`. 
```bash
git clone https://github.com/spaulaus/paass-laughing-conqueror /root/paass-lc
```
We use this location during experiments to limit access to the source code. If you are not running an experiment, clone into anywhere you like. 

## Step 2 - Create a Build Directory
We first need to make a build directory to keep the build files separate from the source code.
```bash
mkdir /root/paass-lc/build
cd /root/paass-lc/build
```

## Step 3 - Building using CMake
Users can choose between two CMake interfaces: command line `cmake` or [gui](#cmake-curses-interface-ccmake) `ccmake`. We recommend `ccmake`. Choose the appropriate section below to build PAASS-LC with [cmake](#cmake) or [ccmake](#ccmake).

### ccmake (recommended)
`ccmake` is a cmake GUI front end that displays options, their values, and descriptions. Invoke it using
```bash
ccmake ../ -DCMAKE_INSTALL_PREFIX=/opt/paass-lc
```
The command `-DCMAKE_INSTALL_PREFIX=/opt/paass-lc` automatically sets the installation path. 

### cmake
CMake requires all options be prepended with `-D` and appended with `=<value>`. For example, to set the installation directory use `-DCMAKE_INSTALL_PREFIX=/opt/paass-lc`. A full list of options is [here](Cmake-Flags). To build without any additional options use 
```bash
cmake ../ -DCMAKE_INSTALL_PREFIX=/opt/paass-lc
```

**Note:** If issues are encountered see [Installation Troubleshooting](Troubleshooting-Installation).

## Step 4 - Compiling
CMake generates the project's Makefile. You can simply compile and install the program using the `make` command. 
```bash
make install
```
You can speed the compilation up by using multiple threads: `-j [numberOfThreads]`. 

## Step 5 - Auto-configure the Acquisition
During the build CMake finds the XIA API, firmware, and PLX API. It uses this information to construct a Pixie-16 configuration file called `pixie-cfg.xml`. The configuration files are generated using 
```bash
make config
```
These files are installed to `${CMAKE_INSTALL_PREFIX}/share/config`. 

## Step 6 - Add PAASS-LC to the Environment
### Environment Modules (recommended) 
After compilation the modulefile is in `/opt/paass-lc/share/modulesfiles/pixieSuite`. We need to create a symbolic link to the module search path.
```bash
ln -s /opt/paass-lc/share/modulefiles/pixieSuite ${MODULESHOME}/modulefiles
```
We can then use the following command to source the PAASS-LC environment
```bash
module load pixieSuite
```
To install the module at load time add the previous line to your `.bash_profile` file or if already using modules simply
use:
```bash
module initadd pixieSuite
```
### .bashrc
We do not recommend this method. Add the following lines to your `.bashrc` or `.bash_profile`
```bash 
PATH=/opt/paass-lc/bin:${PATH}
LD_LIBRARY_PATH=/opt/paass-lc/lib:${LD_LIBRARY_PATH}
CPLUS_INCLUDE_PATH=/opt/paass-lc/include:${CPLUS_INCLUDE_PATH}
LIBRARY_PATH=/opt/paass-lc/lib:${LIBRARY_PATH}
```