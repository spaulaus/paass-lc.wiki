Unfortunately, there is no one universal coding standard for C++. Depending on who you ask you will find different rules
on how to style things. As a base for this discussion I refer you to 
[C++ Coding Standard](http://www.possibility.com/Cpp/CppCodingStandard.html). This guide has in general some of the more 
common style choices we have in this software. The list below details some of the exceptions and summaries to this 
style. 

# IDE
It's highly recommended that you use an IDE for development. They can help alleviate 90% of the most common programming headaches. I use [CLion](https://www.jetbrains.com/clion/). Here are my style settings for CLion: [download](https://drive.google.com/uc?export=download&id=1UXhX_ZHJ5vzO7KXuuhTbm99sK6Ncy2h-). 

# Classes 
* Classes are things: `ExampleClass`
* Methods/functions are actions : `DoSomething()`
* Implementation of classes in files with the same name as the class: `VandleProcessor` defined in VandleProcessor.hpp/cpp
* Only **ONE** Class per file. 
* Private class variables and members are appended with an underscore `myVariable_`
* The order of class methods/variables will be public, protected, private

# Naming Things
* New Experiment Processors will be named after the experiment number, identifier, etc. Failing that use the facility 
and the date. Examples: IS600Processor, JaeaDec2015Processor, etc. 
* New Detector Processors will be named after the type of detector that they are processing. Ex. VandleProcessor, 
DssdProcessor, etc. **make sure that you are not duplicating things that can be handled in other processors**
* Variables have names like `myVariable`
* Namespaces like `ThisNamespace`
* Acronyms only have the first letter capitalized: `DssdProcessor`. **Exception** if starting a variable `dssdHit`.
* Global CONSTANT variables can have forms like `CONSTANT_VARIABLE`
* Fortran functions called as `func_()`
* Files with extensions `.cpp`, `.hpp`, `.f`, `.xml`
* Generic index variables use `i,j,k` or more explicit names such as `mod, ch`; if you need more, consider reorganizing 
your code
* Enumeration types like `EColors` with members `{BLUE, RED, ORANGE}`
* Typedefs with simple names like `word_t`
* Spectrum IDs use namespaces as appropriate and constant names like `D_ENERGY` (1D) or `DD_TIME_ENERGY` (2D, time (y) 
vs. energy (x))

# Includes
* **Every** include file (.hpp) must have an include guard. Include guards take the following form: `_PAASS_FILENAME_HPP_`.
* Includes should be ordered according to
  - The Header for the source file
  - Other headers in the project
  - Other libraries' Headers (e.g. ROOT)
  - C++ system files (e.g. vector)
  - C system files (e.g. ctime)
* Includes should be grouped by their packages

# Formatting
* To make formatting easier with vim, **DO NOT** add the following comment to the end of the file 
  ```c++
  // vim: expandtab tabstop=4 shiftwidth=4 softtabstop=4 autoindent
  ```
  Instead follow one of the examples here, to set a directory dependent style for vim.
  - https://stackoverflow.com/a/456889
  - https://vi.stackexchange.com/a/2134
  - https://vi.stackexchange.com/a/288
* When using curly braces ({}) the opening brace will be on the same line as the call: 
        
        if(dosomething) {
            //do something useful here
        }

* Indentation will be done with 4 spaces, do not use a tab character. Ensure that your editor is setup to replace 
tabs with spaces!!
* Lines are no more than 130 characters long.

[![Analytics](https://beaconimagepaass.appspot.com/UA-116276466-2/wiki/developer-handbook/style?pixel)](https://github.com/spaulaus/ga-beacon)