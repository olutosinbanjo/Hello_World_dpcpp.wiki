# src/usm_hello_world.cpp

In this program, we make use of two dynamically allocated arrays, a and b, the sender and receiver array respectively.

On a selected device, the value of the sender array is copied into the receiver array. 

Finally, the value of the receiver array is printed on the host. 

Let's get into talking about the code line-by-line


## Preprocessor directives 

Lines 15 - 17

```c++ 
#include <CL/sycl.hpp>

#define n 12

```

The first thing we notice here is the inclusion of the SYCL header file which controls every SYCL constructs in the program. 

 and macro. Although the code will print to standard output;
               there is no need to explicitly include other header files. Why ? Transitive header

