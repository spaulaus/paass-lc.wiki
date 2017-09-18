# General Information
We obtain the firmware for the Pixie16 modules directly from XIA. This 
firmware contains proprietary information. If you are working with the UTK 
group, you may be able to obtain a copy of the firmware from your contact. 
Otherwise you will need to contact XIA directly. 

## Firmware Files
### FPGA
* firmware/fippixie16_XXXX.bin
* firmware/syspixie16_XXXX.bin

### DSP
* dsp/Pixie16DSP_XXXX.var
* sdp/Pixie16DSP_XXXX.ldr

These files are specific to a certain type of module (ADC resolution and 
clock speed). The triggering schemes, list mode data formats, pile-up 
rejection, etc. **XIA recommends alwyas using the most recent firmware 
version.** Some detector systems (e.g. VANDLE) have specialized firmware. 
These firmware are discussed below.  

## Currently Recognized DSP Firmware
Unless otherwise specified, each one of these releases marks a change in the 
List Mode Data (LMD) format. These version numbers are used in conjunction 
with the sampling frequency and the bit resolution to decode and analyze data. 

| Version Number | Release Date  | Sampling Frequencies | Bit Resolutions | 
|:---:|:---:|:---:|:---:|
| 17562 | 12/15/2010 | 100       | 12 |
| 20466 | 09/26/2011 | 250       | 12 |
| 27361 | 06/11/2013 | 250       | 12 |
| 29432 | 02/15/2014 | 100, 250, 500 | 12, 14 |
| 30474 | 07/28/2014 | 100, 250, 500 | 12, 14 |
| 30980 | 10/01/2014 | 100, 250, 500 | 12, 14 |
| 30981 | 10/01/2014 | 100, 250, 500 | 12, 14 |
| 31431 | 11/24/2016 | 100, 250, 600 | 12, 14, 16 |
| 36100 | 03/08/2016 | 100, 250, 500 | 12, 14, 16 |
**NOTE : 30474, 30980, 30981, and 34688 have identical data formats.**

**NOTE : 30474, 30980 and 30981 have identical data formats.**

# Specific firmware versions
These firmware revisions were developed specifically for an experiment or for
 a detector system.
##VANDLE
* 2012-11-08
* 2014-10-09 - VANDLE v1.2 - Released for ATLAS 2014 - Added double ended Beta detectors.
* 2014-11-25 - VANDLE v1.2 - Released for 19F(a,n) at HRIBF - Extended timing windows to maximum memory sizes.
* 2016-02-02 - VANDLE v1.3 - Released for HRIBF 2016 - Added single ended neutron detectors and gamma ray trace rejection.