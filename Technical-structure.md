# Technical Structure
LTPV is made of two parts: The first one is a library, creating an XML file gathering information about the profiled program execution. The second one is a viewer, developed in HTML.

# LTPV library
The LTPV library is dynamically loaded on the profiled program when calling "ltpv ./theProgram" using LD_PRELOAD. In particular, it overwrites OpenCL functions calls.

# LTPV viewer
The LTPV viewer displays the XML file previously created. It is made in HTML5/Javascript.