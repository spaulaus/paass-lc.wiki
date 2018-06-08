# Introduction [![Analytics](https://beaconimagepaass.appspot.com/UA-116276466-2/wiki/configuration/analysis/utkscan?pixel)](https://github.com/spaulaus/ga-beacon)
Utkscan requires a configuration file. This guide will walk you through all of the various nodes that can be present 
in the file. 

# Configuration Node
This is the opening of the XML file. The configuration node is the root node for the file. If the configuration node 
is missing, then the entire thing goes belly up.
## Example
```xml
<?xml version="1.0" encoding="utf-8"?>
<Configuration>
    <!-- All of the other nodes must go within this node -->
</Configuration>
```

# Author Node
This node is not used by the software in any way. This node simply serves as a record of who to ~~blame~~ contact in 
the event that you want to use this configuration file. The date, if kept current, can serve as a fingerprint for how
 out of date you might be. 
 
## Example
```xml
<Author>
    <Name>S. V. Paulauskas</Name>
    <Email>stanpaulauskas AT gmail DOT com</Email>
    <Date>June 4, 2017</Date>
</Author>
```
# Description Node
This node contains a description of your experiment. You can add all kinds of information into this node that you may
 want to keep associated with this configuration file. 
 
## Example
```xml
<Description>
A timing setup to measure time difference between two pulser signals
</Description>
```

# Global Node
The Global node contains only three options. The Revision and EventWidth nodes are both critical nodes, and the 
program will throw an `invalid_argument` if they are missing. 

## Children
### Revision **REQUIRED**
This node has an attribute called `value` that can take any value of A, D or F. This should match the format of the 
data that you are attempting to analyze.

### EventWidth **REQUIRED**
EventWidth has two attributes: `unit` and `value`. The `unit` can be s, ms, us or ns. `value` can 
take any positive floating point value. 

### HasRaw
This will enable or disable plotting of the raw histograms 1-1900 in the DAMM histogram. You will still get most of 
the 1800 IDs since they are always useful. It has a single attribute, ```value```, which is a boolean. 

## Example
```xml
<Global>
    <Revision version="F"/>
    <EventWidth unit="s" value="1e-6"/>
    <HasRaw value="true"/>
</Global>
```
# Reject Node
The Reject node sets rejection regions for the data. More than one rejection region can be defined. The values are 
always provided in **seconds**. Any events that arrive within the specified time windows will be ignored and skipped 
by the analysis. They will still be unpacked.

## Example
```xml
<Reject>
   <Time start="300" end="500"/>
   <Time start="10000" end="16000"/>
</Reject>
```
# DetectorDriver Node
The DetectorDriver node setups the main trace analysis, detector processing, and experiment specific processing. It 
is one of the most important nodes if you want to do any complicated analysis. There are two children `Processor` 
and `Analyzer`. Analyzers are responsible for performing trace analysis. Processors perform detector specific  
analysis (ex. VANDLE or DSSD). A subset of processors are dedicated to experiment specific analysis.

## List of known Analyzers:
### CfdAnalyzer
This analyzer performs a CFD on the trace. Care should be taken when using this for timing since the CFD doesn't 
explicitly take into account non-linearities in the leading edge of the waveform. 

If this analyzer is defined the **WaveformAnalyzer must be declared before it**. 

| Attribute | Default Value | Required? | Description |
|-----------|---------------|-----------|-------------|
| type      |    poly       |     Y     | The type of Cfd analysis : polynomial or traditional |

### FittingAnalyzer
This is the main workhorse for the High Resolution Timing analysis. The recommended driver is `gsl`. The `root` based
 driver tends to be slow since there's a lot more complexity involved.  

| Attribute | Default Value | Required? | Description |
|-----------|---------------|-----------|-------------|
| type      |    gsl        |     Y     | The fitting driver : gsl or root |

If this analyzer is defined the **WaveformAnalyzer must be declared before it**.

### TauAnalyzer
This analyzer finds the decay constant of the trace. It may or may not work right. 

### TraceExtractor
This is a simple class that will plot traces as they are defined by the attributes listed below. Useful is you want 
to plot traces from only a specific type of detector. 

| Attribute | Default Value | Required? | Description |
|-----------|---------------|-----------|-------------|
| type    |    None         |     N     |  |
| subtype |    None         |     N     |  |
| tag     |    trace        |     N     |  |

### TraceFilterAnalyzer
This analyzer provides an interface to the TraceFilter class, which performs trapezoidal filtering on the traces. 
It calculates both a trigger and energy filter. The method of this filter is identical to that on-board the Pixie-16 
modules. Note that the energy calculated here will never match the on-board energy.  

| Attribute | Default Value | Required? | Description |
|-----------|---------------|-----------|-------------|
| FinePileup |    false     |     N     | Tells the analyzer to look for pileups in the filters. |

### WaaAnalyzer
This is a quick analyzer that simply finds the maximum based on a weighted average. This method is not recommended 
for signals that are not approximately Gaussian. 

If this analyzer is defined the **WaveformAnalyzer must be declared before it**.

### WaveformAnalyzer
This is the main analyzer for any trace analysis. It finds the waveform, calculates QDCs, averages the baseline, 
calculates the standard deviation of the baseline, etc. **Define this before any other analyzer.** 

| Attribute | Default Value | Required? | Description |
|-----------|---------------|-----------|-------------|
| ignored   |    None       |     N     | A CSV containing types to ignore in the analyzer. |

## List of known Processors:
### BetaScintProcessor
This processor analyzes the `beta_scint` type. It is primarily used in LeRIBSS style experiments when we only had 
beta detectors that used one channel. 

| Attribute | Default Value | Required? | Description |
|-----------|---------------|-----------|-------------|
| gamma_beta_limit   |    200.e-9 |     N     | Defines the limit of time between coincident betas and gammas |
| energy_contraction |    1.0     |     N     | Defines the energy contraction used to plot |

### CloverCalibProcessor
This processor is used to calibrate clovers. It only operates on the `clover` type. 

| Attribute | Default Value | Required? | Description |
|-----------|---------------|-----------|-------------|
| gamma_threshold |    1.0       |     N     | Sets the threshold for the plots  |
| low_ratio       |    1.0       |     N     | Sets the low ratio for low and high gain matching |
| high_ratio      |    3.0       |     N     | Sets the high ratio for low and high gain matching |

### CloverProcessor
This processor is heavily modified for LeRIBSS style experiments. It will operate only on the `clover` type. It will 
provide addback spectra, and allow for gamma-gamma coincidences. 
 
| Attribute | Default Value | Required? | Description |
|-----------|---------------|-----------|-------------|
| gamma_threshold   |    1.0      |     N     | Sets the threshold for the plots |
| low_ratio         |    1.0      |     N     | Sets the low ratio for low and high gain matching |
| high_ratio        |    3.0      |     N     | Sets the high ratio for low and high gain matching |
| sub_event         |    100e-9   |     N     | Sets the width of the sub event for narrowing correlations. |
| gamma_beta_limit  |    200e-9   |     N     | Sets the time limit for beta-gamma coincidences |
| gamma_gamma_limit |    200e-9   |     N     | Sets the time limit for gamma-gamma coincidences |
| cycle_gate1_min   |    0.0      |     N     | Sets the lower limit for cycle time plots.  |
| cycle_gate1_max   |    0.0      |     N     | Sets the upper limit for cycle time plots. |
| cycle_gate2_min   |    0.0      |     N     | Sets the lower limit for cycle time plots. |
| cycle_gate2_max   |    0.0      |     N     | Sets the upper limit for cycle time plots. |

### DoubleBetaProcessor
This only analyzes the `beta:double` type/subtype. These types of beta detectors were implemented for use with VANDLE
. This class can provide a relatively simple way to look at any detector that has two signals. 

### DssdProcessor 
Designed for DSSD detectors. Only works on the `dssd_front` and `dssd_back` types. 

### GeProcessor
A simple processor that handles only the `ge` type and plots only the calibrated energies. 

### Hen3Processor
A processor designed to work with detectors like 3Hen. Only works with the `3hen` type. 

### ImplantSsdProcessor
Designed for the SHE experiments.  Works on the `ssd` type. 

### IonChamberProcessors
Analyzes ion chambers. Works with the `ion_chamber` type

### LiquidScintProcessor
Processes data for liquid scintillators. Does some basic discrimination between particle types. Works with the 
`liquid_scint` type.

### LitePositionProcessor
Works with the `ssd` type and provides some basic position functionality.

### LogicProcessor
While this processor's constructor can take arguments we do not currently use them for anything.  Use this to handle 
beam pulsing, tape moves, and things like that. Works with the `logic`, `timeclass`, and `mtc` types. 

### McpProcessor
Works with the `mcp` class. Performs analysis on MCP signals. 

### NeutronScintProcessor
Does some analysis of neutron detectors. Works with the `neutron_scint` type.

### PositionProcessor
Works with the `ssd` type. Provides some pretty intensive position information for the SHE experiments. 

### PspmtProcessor
Works with the `pspmt` type. Provides position information, for the PSPMT along with a hit pattern. 

### RootProcessor
This processor doesn't analyze any specific detector types. It was originally designed to provide some rudimentary 
ROOT output for the processors. This class will eventually be replaced. 

### TeenyVandleProcessor
Works with the `tvandle` class. Doesn't really do anything additional to the VANDLE processor. 

### TemplateProcessor
Works with the `template` type. 

### VandleProcessor
This is the main processor for VANDLE analysis. Works on the `vandle` type. Detectors such as `beta_scint` or 
`beta:double` that have the `start` tag will act as "start" signals for the ToF analysis.  

| Attribute | Default Value | Required? | Description |
|-----------|---------------|-----------|-------------|
| types       |    medium   |     N     | CSV telling the processor what types of VANDLE to expect. |
| res         |    2.0      |     N     | Sets the offset for DAMM histograms |
| offset      |    1000     |     N     | Sets the resolution of DAMM histograms  |
| NumStarts   |    1        |     N     | Sets the number of starts to expect |
| compression |    1.0      |     N     | Sets the compression factor for the QDC plots. |
  

## Experiment Processors
These processors are specific to experiments. They often have several associated types depending on what needed to be 
accomplished.   
### Anl1471Processor
This processor is for the ANL 1471 experiment conducted at Argonne National Lab in the beginning of 2015. Those data 
serve as the basis for the thesis of S. Z. Taylor. 

### E11027Processor
This is the experiment processor for the (d,n) studies using MoNA-LISA and VANDLE that was headed up by W. A. Peters.

### IS600Processor
This experiment was carried out at ISOLDE in the summer of 2016. The spokesperson for that experiment was A. Gottardo
 and R. Grzywacz. 

### TwoChanTimingProcessor
This is a basic processor written by S. V. Paulauskas that can be used to do some basic timing analysis of just two 
channels. 

### VandleOrnl2012Processor
This processor is used to analyze data from the VANDLE 2012 commissioning experiment at LeRIBSS in the HRIBF at ORNL.
 These data served as the thesis for S. V. Paulauskas 

## Example
``` xml
<DetectorDriver>
    <Analyzer name="WaveformAnalyzer"/>
    <Analyzer name="FittingAnalyzer" type="gsl"/>
    <Processor name="TemplateProcessor"/>
    <Processor name="GeProcessor"/>
    <Processor name="TemplateExpProcessor"/>
</DetectorDriver>
```

# Map Node
The map node is most likely the most important node contained in the configuration file. Use it to map Module/Channel 
combinations to a specific type/subtype of detector. There are quite a number of options here and this can be the 
biggest source of headaches for users. Read this section carefully and let us know if you find any errors.  
 
The Map node has one optional attribute, `verbose`, which is a boolean. If this attribute is omitted then the 
verbosity will default to `false`. Setting `verbose="true"` will output all Modules/Channels defined in the 
Map node along with their calibrations and settings.

## Example
```xml
<Map verbose="true">
 <!-- All of the Modules and channels will get defined in here. -->
</Map>
```

## Module Node
There is one recognized child, `Module`. The Module node has three attributes : `number`, `frequency`,
and `firmware`. `Number` represents the number of the module in the system (zero counting). For example, the 
module in Slot 2 of the crate will be `number="0"`. `Frequency` is the module's sampling frequency, i.e. 250 
MS/s for Rev F. Finally, `firmware` is the version of the firmware that was loaded into the module, ex. 30474. If 
`firmware` and `frequency` are omitted. Then you **must** specify the firmware and frequency from the command 
line. To reiterate, you should either specify the `firmware` and `frequency` for **all** modules in the 
configuration file or specify the values in the command line. For known values of the Frequency and Firmware please 
see [this page](pixie-firmware-information)

### Attributes
| Attribute | Default Value | Required? | Description |
|-----------|---------------|-----------|-------------|
| number    |    None       |     Y     | Number of the module in the system. |
| firmware  |    None       |     N     | Firmware loaded on the module |
| frequency |    None       |     N     | Sampling ADC frequency of the module  |

## Example
```xml
<Module number="0" frequency="" firmware="">
 <!-- All of the channels will go here. -->
</Module>
```

## Channel Node
`Module` has a single recognized child, `Channel`. `Channel` has four attributes: `number`, `type`, 
`subtype`, and `tags`. The first three attributes are required. `tags` is an optional attribute that can 
be used to enable special behavior. You can use any combination of type/subtype in the channel specifications, there is 
no restriction. Only certain types/subtypes are able to be processed by the predefined processors. Please see the 
[Detector Driver](#detectordriver-node) section for more information on the types that the Processors can process.

### Attributes 
| Attribute | Default Value | Required? | Description |
|-----------|---------------|-----------|-------------|
| number    |     None      |     Y     | The physical channel number. |
| type      |     None      |     Y     | Detector type to use for analysis. |
| subtype   |     None      |     Y     | Detector subtype to use for analysis. |
| tags      |     None      |     N     | Tags for special processing. |

**NOTE1: There is a special type/subtype combination ignore:ignore that will cause the channel to be ignored in the 
analysis.**
**NOTE2: The `start` tag notifies the VandleProcessor that this channel will be used for ToF analysis.**
**NOTE3: There is an additional type called `generic` that provides a way to access information for detectors that 
may not fall into a specific processor category.**

### Energy Calibrations
Energy calibrations are used to calibrate the on-board energy, which is stored in the private variable 
XiaData::energy_. Omitting this node assumes no calibration, and the calibration will return 0. The function 
coefficients **must** be input in ascending power order. 

#### Attributes
This node has three attributes: ```model```, ```min```, and  ```max```. Min and max are optional attributes. If the 
limits  are not provided a range of [0,inf] will be assumed. Multiple ranges can be defined, and they can overlap. If 
ranges overlap then we use the first defined model. 

| Attribute | Default Value | Required? | Description |
|-----------|---------------|-----------|-------------|
|  model    |      None     |     Y     | The calibration model that you want. Choose from the list below. |
|  min      |       0       |     N     | The low bound for the calibration. |
|  max      |      inf      |     N     | The upper bound for the calculation. |

#### Models
| Name       | Free Params | Equation      | Notes |
|------------|:-----------:|:-------------:|-------|
| linear     |      2      | ![eqn:line]   |       |
| quadratic  |      3      | ![eqn:quad]   |       |
| cubic      |      4      | ![eqn:cube]   |       |
| polynomial |      n      | ![eqn:poly]   | Generalized version of first 3; can be slowwww |
| hyplin     |      3      | ![eqn:hyplin] | Suitable for low energy calibrations  |

[eqn:line]: http://chart.apis.google.com/chart?cht=tx&chl=f(x)=a_0%2Ba_1*x
[eqn:quad]: http://chart.apis.google.com/chart?cht=tx&chl=f(x)=a_0%2Ba_1*x%2Ba_2*x^2
[eqn:cube]: http://chart.apis.google.com/chart?cht=tx&chl=f(x)=a_0%2Ba_1*x%2Ba_2*x^2%2Ba_3*x^3
[eqn:poly]: http://chart.apis.google.com/chart?cht=tx&chl=f(x)=a_0%2Ba_1*x...a_n*x^n
[eqn:hyplin]: http://chart.apis.google.com/chart?cht=tx&chl=f(x)=a_0/x%2Ba_1%2Ba_2*x

#### Example
```xml
<Calibration model="quadratic" min="0" max="100">
    -0.912 0.625 1.2390e-5
</Calibration>
```

### Walk Calibrations
Walk calibrations adjust for time walk in the on-board trigger filter. If you are performing timing using the trigger 
filter or the high resolution timing then you should consider a walk correction. Omitting this node assumes no 
calibration, and the calibration will return 0. The function coefficients **must** be input in ascending power order. 

These models expect times to be in pixie "natural" units, i.e. clock-ticks. 

#### Attributes
This node has three attributes: ```model```, ```min```, and  ```max```. Min and max are optional attributes. If the 
limits  are not provided a range of [0,inf] will be assumed. Multiple ranges can be defined, and they can overlap. If 
ranges overlap then we use the first defined model. 

| Attribute | Default Value | Required? | Description |
|-----------|---------------|-----------|-------------|
|  model    |      None     |     Y     | The calibration model that you want. Choose from the list below. |
|  min      |       0       |     N     | The low bound for the calibration. |
|  max      |      inf      |     N     | The upper bound for the calculation. |

#### Models
| Name | Free Params | Equation      | Notes |
|------|:-----------:|:-------------:|-------|
| A    |      5      | ![eqn:A]  | Derived for Clovers/Betas in 85,86Ga exp. |
| B1   |      4      | ![eqn:B1] | For low energy Clovers/Beta in 93Br |
| B2   |      2      | ![eqn:B2] | For mid-high energy Clovers/Beta in 93Br |
| VS   |      0      |           | For use with vandle/small w/ "default" fit parameters, Rev F |
| VD   |      0      |           | For use with vandle/small w/ "default" fit parameters, Rev D  |

[eqn:A]: http://chart.apis.google.com/chart?cht=tx&chl=f(x)=a_0%2Ba_1/(a_2%2Bx)%2Ba_3*exp(-x/a_4)
[eqn:B1]: http://chart.apis.google.com/chart?cht=tx&chl=f(x)=a_0%2B(a_1%2Ba_2/(x%2B1))*exp(-x/a_4)
[eqn:B2]: http://chart.apis.google.com/chart?cht=tx&chl=f(x)=a_0%2Ba_1*exp(-x/a_2)

#### Example
```xml
<Channel number="0" type="" subtype="" tags="">
<WalkCorrection model="A">
    2.322 12487.727 432.257 19.268 140.189
</WalkCorrection>
</Channel>
```

### Trace Node
This node contains information related to trace analysis. The WaveformAnalyzer uses this information to perform its 
calculations. 
 	 
#### Attributes
| Attribute | Default Value | Required? | Description |
|-----------|---------------|-----------|-------------|
| delay               | None | Y | Tells us where we should start looking for the waveform. **Units are Samples.** |
| DiscriminationStart |  3   | N | Where we should start our secondary sum of the waveform for discrimination. |
| baselineThreshold   |  3   | N | The threshold for the standard deviation of the baseline for trace rejection. |
| RangeLow            |  5   | N | This is the low range for the waveform measured from the maximum. |
| RangeHigh           | 10   | N | This is the high range for the waveform measured from the maximum. |

**NOTE : The waveform range is defined as [MaxPosition - Low, MaxPosition + High].**

### Example
```xml
<Channel number="0" type="" subtype="" tags="">
    <Trace delay="" baselineThreshold="" RangeLow="" RangeHigh=""/>
</Channel>
```

### Fit Node
This node contains information necessary for the high resolution fitting of traces. I recommend only the 
[Vandle Timing Function](http://www.sciencedirect.com/science/article/pii/S0168900213015672). Be warned that the 
paper has a typo and the actual function is as follows. 
![func:vandletiming]

[func:vandletiming]: http://chart.apis.google.com/chart?cht=tx&chl=f(x)=
 
#### Attributes
| Attribute | Default Value | Required? | Description |
|-----------|---------------|-----------|-------------|
| beta      | 0.254373      |     N     | The first parameter for the fitting function. |
| gamma     | 0.208072      |     N     | The second parameter for the fitting function. |

### Example
```xml
<Channel number="0" type="" subtype="" tags="">
    <Fit beta="0.254373" gamma="0.208072"/>
</Channel>
```

### Cfd Node
This node provides the arguments necessary for CFD analysis of traces. You can learn more about how CFDs work 
[here](https://jrm.phys.ksu.edu/Resource/Pubs/CFD/CFD.html).

#### Attributes
| Attribute | Default Value | Required? | Description |
|-----------|---------------|-----------|-------------|
| f         | 0.8           |     N     | The fraction for scaling the CFD. |
| d         | 1             |     N     | The delay of the CFD |
| l         | 0             |     N     | Not currently used. |

#### Example
```xml
<Channel number="0" type="" subtype="" tags="">
    <Cfd f="125" d="125" l="10"/>
</Channel>
```

### Filter Node
This node provides information necessary for trace filtering. The two children `Trigger` and `Energy` must be defined. 
They each have the same arguments `l`, `g`, and `t`. These arguments must be provided in units of ns.   

#### Attributes
| Attribute | Default Value | Required? | Description |
|-----------|---------------|-----------|-------------|
| l         | 100           |     Y     | Risetime to use for the filter. |
| g         | 100           |     Y     | Flattop for the filter. |
| t         | 1             |     Y     | Threshold (Trigger) or Tau (Energy) of the filter. |
| unit      | ns            |     N     | Used just to remind the user of the units. |

#### Example
```xml
<Channel number="0" type="" subtype="" tags="">
    <Filter>
        <Trigger l="125" g="125" t="10" unit="ns"/>
        <Energy l="300" g="300" t="50" unit="ns"/>
    </Filter>
</Channel>
```

## Putting them all together
```xml
<Map verbose_map="True" verbose_calibration="True" verbose_walk="True">
    <Module number="0" frequency="250" firmware="30474">
        <Channel number="0" type="ge" subtype="clover_high">
            <Calibration model="quadratic" min="0" max="100"> -0.912 0.625 1.2390e-5 </Calibration>
            <Calibration model="linear" min="100"> 0.1 0.515 </Calibration>
            <WalkCorrection model="A"> 2.322 12487.727 432.257 19.268 140.189 </WalkCorrection>
            <Filter>
                <Trigger l="125" g="125" t="10" unit="ns"/>
                <Energy l="300" g="300" t="50" unit="ns"/>
            </Filter>
        </Channel>
        <Channel number="1" type="beta_scint" subtype="beta" tags="start"> 
            <Trace delay="85" baselineThreshold="3.0" RangeLow="5" RangeHigh="10"/>
            <Cfd f="0.8" d="1" l="0"/>    
        </Channel>
        <Channel number="2" type="vandle" subtype="medium" tags="left"> 
            <Trace delay="85" baselineThreshold="3.0" RangeLow="5" RangeHigh="10"/>
            <Fit beta="0.254373" gamma="0.208072"/>
        </Channel>
        <Channel number="3" type="vandle" subtype="medium" tags="right"> 
           <Trace delay="85" baselineThreshold="3.0" RangeLow="5" RangeHigh="10"/>
           <Fit beta="0.254373" gamma="0.208072"/>
           You can also add notes like this, that the program will ignore. 
        </Channel>
    </Module>
</Map>
```

# TimeCalibration Node
We use time calibrations to calibrate the VANDLE ToF spectra. These calibrations are discussed in more detail on the 
[[Time Calibrations]] page. If there is a request for a bar that doesn't have a calibration the calibration will 
return 0. 

```xml
<TimeCalibration verbose_timing="False">
    <Vandle>
        <small>
            <Bar number="25" lroffset="" z0="" xoffset="" zoffset="">
                <TofOffset location="" offset=""/>
            </Bar>
        </small>
    </Vandle>
</TimeCalibration>
```

# Vandle Node
This node contains information that's only useful to the VandleProcessor.

**NOTE: There is currently no error checking on the units for these parameters.** 

## Children:
* **SpeedOfLightSmall** - Speed of light in a small VANDLE module in cm/ns
* **SpeedOfLightMedium** - Speed of light in a medium VANDLE module in cm/ns
* **SpeedOfLightBig** - Speed of light in a big VANDLE module in cm/ns
	 
## Example
```xml
<Vandle>
    <SpeedOfLightBig unit="cm/ns" value="15.22998"/>
    <SpeedOfLightMedium unit="cm/ns" value="15.5"/>
    <SpeedOfLightSmall unit="cm/ns" value="12.65822"/>
</Vandle>
```

# TreeCorrelator Node
Editor's note: This section needs to be updated and expanded for clarity.

Create here tree of correlations for the experiment. The root element of . Basic places are created automatically 
from entries in the Map section using type_subtype_location pattern.

Each <Place> element has a following attributes:

## Attributes
| Attribute | Default Value | Required? | Description |
|-----------|---------------|-----------|-------------|
| name        | None        |     Y     | Tokens are separated by '_'. The last token is an int (X)  or a range (Y-Z) |
| type        | See Notes   |     N     | A type from the following table. Missing or empty ("") type assumes it exists. |
| replace     | false       |     N     | Will replace an existing place with the one defined here. |
| fifo        | 2           |     N     | Depth of the place's FIFO. |
| low_limit   | ns          |     N     | Required for PlaceThreshold and PlaceThresholdOR, defines lower threshold limit. |
| high_limit  | ns          |     N     | Required for PlaceThreshold and PlaceThresholdOR, defines upper threshold limit. |
| coincidence | true        |     N     | Defines what type of relationship with the parent node.  |
| init        | false       |     N     |  |
| coincidence | true        |     N     |  |
| reset       | true        |     N     |  |

## Known Types
| Type | Description | 
|------|-------------|
| PlaceDetector | A place that defines either a physical or virtual detector type. |
| PlaceThreshold | A place whose children are only added to the FIFO if they fall in the threshold range. |
| PlaceOR | A place that is a logical OR between all children. |
| PlaceAND | A place that is a logical AND between all children. |
| PlacePlaceThresholdOR | A place that is a combination of an OR and Threshold. |
| PlaceCounter | A place that simply counts when the children are present. |

**NOTE: There may be places missing from this list.**

```xml
<TreeCorrelator name="root" verbose="False">
    <Place type="PlaceOR" name="Beta" fifo="10">
        <Place type="PlaceThreshold" name="template_start_0" low_limit="10.0" high_limit="16382" fifo="5" replace="true"/>
    </Place>

    <Place type="PlaceOR" name="Gamma">
        <Place type="PlaceOR" name="Clover0">
            <Place type="PlaceThreshold" name="ge_clover_high_0-3" low_limit="20.0" high_limit="99999" replace="true"/>
        </Place>
    </Place>

    <Place type="PlaceAND" name="GammaWOBeta">
        <Place type="" name="Gamma" coincidence="true"/>
        <Place type="" name="Beta" fifo="10" coincidence="false"/>
    </Place>

    <Place type="PlaceDetector" name="TapeMove" reset="false"/>
    <Place type="PlaceDetector" name="Beam" reset="false"/>
    <Place type="PlaceDetector" name="Cycle" reset="false"/>
</TreeCorrelator>
```

# Notebook Node
Configuration of Notebook object that saves handy notes (things that are not easy to present on graph e.g. single 
event details). 

## Attributes
| Attribute | Default Value | Required? | Description |
|-----------|---------------|-----------|-------------|
| file      |    None       |     Y     | File name that you want to write to. |
| mode      |    a          |     N     | 'a' for append, 'r' for replace |

```xml
<NoteBook file='notes.txt' mode='a'/>
```