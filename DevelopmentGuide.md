### Getting started with development
Unfortunately there isn't much documentation available besides the comments and doxygen docs. The following describes a way that I have gotten into hacking on lightspark. This list does not need to be followed strictly, its purpose is to help out people that are interested in joining development but don't know where and how to start.

* Read over a couple of functions in scripting/toplevel.cpp and make sure you look up each of the class declarations.
* Pick some simple unimplemented functions in scripting/toplevel.cpp referring back to the AS reference
* Keep reading and coding, you will eventually start getting used to the internal structures and flow of lightspark.
* Do not be shy to ask any questions about the code.
* Have fun! Once you get familiar with how toplevel is implemented, you can choose to keep implementing unimplemented functions, or follow what you're interested in.

### Source Code Structure
* backends - Contains code for interaction with the system: graphics, sound, networking and so on
   decoder.{h,cpp} handles compressed video and audio decoding using FFMpeg
   extscriptobject.{h,cpp} contains classes used to communicate between ActionScript? and the external host (e.g.: web browser using NPAPI) via the ExternalInterface? AS3 class. These classes are specialized by classes dependent on the external host (see plugin/npscriptobject.{h,cpp})
   geometry.{h,cpp} handles conversion from shape data stored inside SWF to internal data format
   graphics.{h,cpp} handled rendering of content to GL textures
   input.{h,cpp]} input handling
   netutils.{h,cpp} Code to handle downloading of data from the net using libCURL (when running in plugin mode lightspark uses the browser infrastructure to download data. See plugin/plugin.{h,cpp}
   rendering.{h,cpp} blits all the content textures together to generate the final image
   security.{h,cpp} contains code for handling and consulting cross domain policy files and deciding whether access to a given resource should be allowed, depending on the information found in those policy files.
   urlutils.{h,cpp} contains code for parsing and creating URLs.
* conf - CMake helpers to find some libraries in a (hopefully) cross platform way
* debian - Debian packaging configuration
* docs - Doxygen documentation will be built here
* docs/man - Small man page for lightspark
* media - Contains icons
* parsing - Code to parse SWF, FLV and AMF3 data
* platforms - Platform specific code
* plugin - contains Netscape Plugin API (de facto standard for everything beside Microsoft IE) related files
npscriptobject.{h,cpp} contains classes specializing those in backends/extscriptobject.{h,cpp}. These classes provide the link between ActionScript? and Javascript via NPAPI.
plugin.{h,cpp} contains code working with NPAPI for both downloading of data (specializing classes found in backends/netutils.{h,cpp}) and for starting and stopping a new plugin instance.
npn_gate.cpp and npp_gate.cpp contain the glue for using NPAPI functions.
* scripting - contains support for the ActionScript 3 runtime
* scripts - contains some useful scripts. (E.g.: youtube args dumper so you can play youtube's videos in the standalone player)
* tests - contains tests for particular actionscript features (see "Running tests" below)

### References
* ActionScript 3 reference: http://www.adobe.com/livedocs/flash/9.0/ActionScriptLangRefV3/
* AVM2 opcodes reference: http://www.adobe.com/devnet/actionscript/articles/avm2overview.pdf
* SWF version 10 reference: http://www.adobe.com/devnet/swf/
