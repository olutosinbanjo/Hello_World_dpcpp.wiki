# 4.0. Basic structure of a DPC++ program

## Header File and namespace

In a DPC++ program, the header file is <CL/sycl.hpp>, which must be included at the beginning of any DPC++ source file. It contains the functions, data type and macros used in DPC++. 

Including the use of a namespace is optional. The namespace used can be based on the SYCL* 2020 support or the SYCL* 1.2.1 support. 

(For the codes used in this material, I have intentionally not used the line *using namesapce*, I instead, chose to verbosely called all functions in the DPC++ with cl::sycl::...)

```

#include <CL/sycl.hpp>

using namespace sycl;

using namespace cl::sycl; 

```


