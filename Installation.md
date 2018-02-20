The following page provides information about how to install PAASS on a new system. This guide will cover installation 
of the PLX SDK, XIA Pixie API, and the PAASS software itself. The system has been tested with CentOS 7 as the 
recommended operating system. Both the PLX SDK (PLX) and the XIA Pixie API (XIA) can be obtained directly from 
[XIA's webpage](https://support.xia.com/default.asp?W372). If issues are encountered that are not explained here see 
[Installation Troubleshooting](Troubleshooting-Installation).

The installation is broken down into the following sections
* [Third Party Package Configuration](#third-party-package-configuration)
* [Required Packages](#required-packages)
* [Highly Recommended Packages](#highly-recommended-packages)
* [PLX SDK](#plx-sdk)
* [Load / Unload the PLX Driver](#load--unload-the-plx-driver)
* [Startup Service](#startup-service)
* [XIA Pixie16 API](#xia-pixie16-api)
* [PAASS](#paass)

The following commands expect to be in the super user environment. Start by typing the following command to log in as 
the root user.
```
su
```

***
# Third-Party Package Configuration
PAASS has depends on a number of third party packages. For the standard packages available in most package manager the 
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
```
yum install gcc gcc-c++ kernel-devel git cmake ncurses-devel
```

## Highly Recommended Packages
These are packages that are not explicitly necessary to build and run PAASS, but provided a significant reduction in 
difficulty or provide enhanced features.
* [ccmake](Third-Party-Packages#cmake-curses-interface-ccmake)
* [root](Third-Party-Packages#cern-root)
* [environment-modules](Third-Party-Packages#environment-modules-environment-modules)

You can install all of the required packages at once with the following command:
```
yum install git ccmake root root-physics root-multiproc environment-modules
```

**Note:** It's recommended that you install ROOT from source. Standard packages may not have all the necessary 
dependencies.

***
# PLX SDK
The Pixie16 system makes use of PLX 9054 chips for communication. A driver and SDK need to be built and installed for 
PAASS implementation. We recommend PLX version 7.1.0. 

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
### Startup Service (recommended)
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
```
cd ${HOME}
git clone https://github.com/spaulaus/xia-api.git
cd xia-api
mkdir build
cmake ../ -DCMAKE_INSTALL_PREFIX=/opt/
make install -j4
```
## Step 2 - Install your firmware
The firmware typically comes packaged in a gzipped tarball (extension tgz) name with the following format: `YYYY-MM-DD-BBbMMMm-*.tgz`. Where YYYY is the year, MM is the month and DD is the date of release. The BB and MMM signify the intended module's ADC resolution in bits and the frequency respectively. Finally, the wild card * is a description of the feature set in that firmware version, for example vandle or general. Once this file has been obtained the following set of commands will extract the files to the typical destination of `/opt/xia`.

We will use the most recent version of the firmware as an example.

**WORK IN PROGRESS WILL BE UPDATED ON 02/20/2018**
```
mkdir /opt/xia
cd /opt/xia
tar xzf *-*-*-*b*m-*.tgz
ln -s *-*-*-*b*m-* current
```

The software can now be built using the following:
```
cd current/software
make
```

***
# PAASS
Finally, we can construct the PAASS package. We typically make a clone of this git-repository and store it in 
`/root/paass`. This location ensures that standard users will not have access to the source and therefore cannot 
make any changes during an experiment.
```
git clone https://github.com/pixie16/paass /root/paass
```

## Build Environment
We first need to make a build directory to keep the build files separate from the source code.
```
mkdir /root/paass/build
cd /root/paass/build
```

## PAASS CMake
PAASS Can be configured in a number of different ways using various [CMake options](Cmake-Flags). There are two choices 
for cmake interface either the standard command line `cmake` or the 
[optional curses cmake gui](#cmake-curses-interface-ccmake) `ccmake`. We recommend the optional `ccmake` package as it 
reduces the chance of making mistakes. Choose the appropriate section below to compile PAASS with [cmake](#cmake) or 
[ccmake](#ccmake).

### cmake
CMake requires that all options be prepends with `-D` then appended with a `=` followed by the value of the option. For 
example the typical install location would read `-DCMAKE_INSTALL_PREFIX=/opt/paass`. For a full list of these options 
see the [Cmake Flags page](Cmake-Flags). For a standard compilation one would type the following in the `build` 
directory.
```
cmake .. -DCMAKE_INSTALL_PREFIX=/opt/paass
```

### ccmake
Alternatively, one can use `ccmake` as a GUI front end which indicates the chosen values for all options and provides 
description about those options. This is an optional package as described [above](#cmake-curses-interface-ccmake). Using
 CCMake we can simply invoke it with `ccmake ..` from the `build` directory, but we prefer the following command which 
 sets the install prefix.
```
ccmake .. -DCMAKE_INSTALL_PREFIX=/opt/paass
```

If issues are encountered that are not explained here see [Installation Troubleshooting](Troubleshooting-Installation).

## Compiling PAASS
After CMake has completed generating the make file used for compilation we simply need to compile the package using the 
command `make`. To speed things up we can specify to use multiple threads for compilation with the optional argument 
`-j [numberOfThreads]`. We indicate that we would like to install the package to the specified install prefix by adding 
the option `install`.
```
make install
```

## Autoconfigure PAASS
The CMake files are capable of producing a guess at the configuration files need to run the `poll2` and associated 
programs. These files are installed to `${CMAKE_INSTALL_PREFIX}/share/config` and can be created by typing the following
 in the `paass/build` directory.
```
make config
```

## Adding PAASS to the Environment
Finally, after configuration and installation is complete PAASS needs to be added to the path. Traditionally this has 
been done by modifying your environment via a `.bash_profile` for example. We suggest instead you make use of 
[environment-modules](#environment-modules-environment-modules). Be sure to log out and log back in after installation 
of environment-modules.

After compilation is completed a module file has been created in `/opt/paass/share/modulesfiles/pixieSuite` and we need 
to create a symbolic link to the module search path.
```
ln -s /opt/paass/share/modulefiles/pixieSuite ${MODULESHOME}/modulefiles
```
We can then use the following command to source the PAASS environment
```
module load pixieSuite
```
To install the module at load time add the previous line to your `.bash_profile` file or if already using modules simply
use:
```
module initadd pixieSuite
```
