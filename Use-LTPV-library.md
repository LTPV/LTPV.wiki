Include ltpv header 
====================

    #include <ltpv.h>

Track OpenCL kernels and data transfer
======================================

Since LTPV overwrite OpenCL function calls,
you have nothing particular to do appart launching your program with : 

    ltpv ./my_gpu_program # this version will launch firefox when your program ends

or

    LD_PRELOAD=/path/to/libLTPV.so ./my_gpu_program

Track CPU functions
===================

You can track CPU function by surrounding your code with:

    LTPV(my_function_to_track());

or 

    LTPV(my_function_to_track(), "My GPU function");

or

    LTPV(my_function_to_track(), "My GPU function", [id of the displayed queue on the viewer] );

gather OpenCL profiling data before the end of the program.
=========================================================
If you want to gather profiling infos. before the program ends (for example to get profiling information from intel OpenCL implementation)

    LTPV_OPENCL_FINISH();

