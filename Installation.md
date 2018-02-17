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
* [gcc](Third-Party-Packages#gnu-compiler-collection-gcc)
* [gcc-c++](Third-Party-Packages#gnu-compiler-collection-gcc-c)
* [kernel-devel](Third-Party-Packages#kernel-development-package-kernel-devel)
* [git](Third-Party-Packages#git-version control-git)
* [cmake](Third-Party-Packages#cmake-cmake)
* [ncurses-devel](Third-Party-Packages#new-curses-ncurses-devel)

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
PAASS implementation. The current version of the PLX SDK as of this writing is 7.1.1.

First we need to install the PlxSdk assuming that the `PLX_SDK_Linux_v7_11_final_2014-03-04.zip` has been provided.
```
mkdir -p /opt/plx/7.1.1
ln -s 7.1.1 /opt/plx/current
cd /opt/plx/7.1.1
unzip PLX_SDK_Linux_v7_11_final_2014-03-04.zip
tar xf PlxSdk.tar
```

We then need to compile and build the sdk.
```bash
cd PlxSdk
export PLX_SDK_DIR=$PWD
make all
```

## PLX API Library Symbolic Link
A symbolic link to the library will need to be created using the following command.
```
ln -s PlxApi.a PlxApi/Library/libPlxApi.a
```

## PLX 9054 Chip Set Driver
We need a specific driver for the PLX 9054 chip set. We can now build the driver with the following commands.
```
cd Driver
./builddriver 9054
```

## Load / Unload the PLX Driver
### Startup Service (recommended)
Most modern distributions use systemd to control their services. Systemd replaces the old init.d system. We will only
provide instructions on installing the boot scripts for systemd.

**Note:** Be aware that the crate needs to be connected to the computer and powered on prior to booting the computer to 
guarantee proper communication.

#### plx.service installation  
```bash
cd /etc/systemd/system
wget https://raw.githubusercontent.com/spaulaus/paass-laughing-conqueror/master/Share/plx/systemd/plx.service
echo -e '#!/bin/bash' | cat - /opt/plx/current/Bin/Plx_load > /tmp/out && mv /tmp/out /opt/plx/current/PlxSdk/Bin/Plx_load
echo -e '#!/bin/bash' | cat - /opt/plx/current/Bin/Plx_unload > /tmp/out && mv /tmp/out /opt/plx/current/PlxSdk/Bin/Plx_unload
systemctl enable plx
systemctl start plx
```

**Note:** We need to add a [hashpling](https://en.wikipedia.org/wiki/Shebang_(Unix)) to the top of `Plx_load/unload`.
The hashpling tells systemd that we want to run the scripts using bash. Without the hashplings plx.service will fail 
to load.  

### Manually
The following section describes how to load or unload the PLX driver. This does not need to be done during installation,
but is required prior to attempting to communicate with a Pixie16 system. Instead of performing the following procedure
we suggest you setup a [startup service](#startup-service) that loads the driver when the computer boots.

`Plx_load` or `Plx_unload` are bash scripts that provide the ability to load or unload the drivers. The `PLX_SDK_DIR` 
environment variable must be set before these scripts are run. We can use the following command to set the variable for 
one time use and run the command.
```
PLX_SDK_DIR=/opt/plx/current/PlxSdk /opt/plx/current/PlxSdk/Bin/Plx_load 9054
```

To set the variable permanently, you can add the following line to your bashrc: 
```bash
echo "PLX_SDK_DIR=/opt/plx/current/PlxSdk" >> ~/.bashrc
```

***
# XIA Pixie16 API
The XIA Pixie16 API software and firmware typically comes packaged in a gzipped tarball (extension tgz) name with the 
following format: `YYYY-MM-DD-BBbMMMm-*.tgz`. Where YYYY is the year, MM is the month and DD is the date of release. 
The BB and MMM signify the intended module's ADC resolution in bits and the frequency respectively. Finally, the wild 
card * is a description of the feature set in that firmware version, for example vandle or general. Once this file has 
been obtained the following set of commands will extract the files to the typical destination of `/opt/xia`.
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
