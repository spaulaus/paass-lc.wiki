# Introduction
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

You can install all of the required packages at once with the following command:
```bash
yum install gcc gcc-c++ kernel-devel git cmake ncurses-devel
```

## Highly Recommended Packages
These are packages that are not explicitly necessary to build and run PAASS-LC, but provided a significant reduction in 
difficulty or provide enhanced features.
* [ccmake](Third-Party-Packages#cmake-curses-interface-ccmake)
* [root](Third-Party-Packages#cern-root)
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
cmake ../ -DCMAKE_INSTALL_PREFIX=/opt/
make install -j4
```
## Step 2 - Install your firmware
The firmware is packaged in a gzipped tarball (extension tgz). The name has the following format: `YYYY-MM-DD-BBbMMMm-*.tgz`. YYYY is the year, MM is the month, and DD is the date of release. BB and MMM signify the module's bit resolution and frequency respectively. Finally, the wild card (*) is a description of the feature set in that firmware version, for example vandle or general. For example, `2016-04-11-14b250m-general.tgz`.

```bash
cd /opt/xia/firmwares
cp <path to firmware tarball>/*-*-*-*b*m-*.tgz .
tar xzf *-*-*-*b*m-*.tgz
cd *-*-*-*b*m-* 
rm -rf software test
```
We remove the software and test directories. These are part of the Pixie-16 API that we installed earlier. 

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

## Step 3 - Build the Software using CMake
PAASS-LC has many [CMake options](Cmake-Flags). There are two choices 
for cmake interface either the standard command line `cmake` or the 
[optional curses cmake gui](#cmake-curses-interface-ccmake) `ccmake`. We recommend the optional `ccmake` package as it 
reduces the chance of making mistakes. Choose the appropriate section below to compile PAASS-LC with [cmake](#cmake) or 
[ccmake](#ccmake).

### cmake
CMake requires that all options be prepends with `-D` then appended with a `=` followed by the value of the option. For 
example the typical install location would read `-DCMAKE_INSTALL_PREFIX=/opt/paass-lc`. For a full list of these options 
see the [Cmake Flags page](Cmake-Flags). For a standard compilation one would type the following in the `build` 
directory.
```bash
cmake .. -DCMAKE_INSTALL_PREFIX=/opt/paass-lc
```

### ccmake
Alternatively, one can use `ccmake` as a GUI front end which indicates the chosen values for all options and provides 
description about those options. This is an optional package as described [above](#cmake-curses-interface-ccmake). Using
 CCMake we can simply invoke it with `ccmake ..` from the `build` directory, but we prefer the following command which 
 sets the install prefix.
```bash
ccmake .. -DCMAKE_INSTALL_PREFIX=/opt/paass-lc
```

If issues are encountered that are not explained here see [Installation Troubleshooting](Troubleshooting-Installation).

## Compiling PAASS-LC
After CMake has completed generating the make file used for compilation we simply need to compile the package using the 
command `make`. To speed things up we can specify to use multiple threads for compilation with the optional argument 
`-j [numberOfThreads]`. We indicate that we would like to install the package to the specified install prefix by adding 
the option `install`.
```bash
make install
```

## Autoconfigure PAASS-LC
The CMake files are capable of producing a guess at the configuration files need to run the `poll2` and associated 
programs. These files are installed to `${CMAKE_INSTALL_PREFIX}/share/config` and can be created by typing the following
 in the `paass-lc/build` directory.
```bash
make config
```

## Adding PAASS-LC to the Environment
Finally, after configuration and installation is complete PAASS-LC needs to be added to the path. Traditionally this has 
been done by modifying your environment via a `.bash_profile` for example. We suggest instead you make use of 
[environment-modules](#environment-modules-environment-modules). Be sure to log out and log back in after installation 
of environment-modules.

After compilation is completed a module file has been created in `/opt/paass-lc/share/modulesfiles/pixieSuite` and we need 
to create a symbolic link to the module search path.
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
