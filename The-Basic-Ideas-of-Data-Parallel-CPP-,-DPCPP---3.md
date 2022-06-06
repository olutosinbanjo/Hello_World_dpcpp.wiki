# 4.0. Basic structure of a DPC++ program

 
## 4.1 Header File and namespace

As of now, the feature specifications in DPC++ are based on SYCL* 2020 and SYCL *1.2.1. In a DPC++ program, the header file is `<CL/sycl.hpp>`, which must be included at the beginning of any DPC++ source file. <!--It contains the functions, data type and macros used in DPC++. -->

Furthermore, DPC++/SYCL* 2020 uses the `sycl` namespace (DPC++/SYCL* 1.2.1 uses `cl::sycl`). To avoid repetitive use of the namespace throughout a program, the directive `using` can be used to specify what namespace to use. This is however optional. <!--For beginners, I will advise not including the use of a namespace; why ? For familiarity of identifiers associated with the namespace.-->

<!--(For the codes used in this material, I have intentionally not used the line *using namespace*, I instead, chose to verbosely called all functions in the DPC++ with cl::sycl::...I also made use of the SYCL* 1.2.1 support, feel free to try it with the SYCL* 2020 support).-->

```c++

#include <CL/sycl.hpp>

using namespace sycl;

// can also use: using namespace cl::sycl; 

```

## 4.2 The try{...}catch statement

In DPC++ two kinds of exceptions otherwise referred to as errors can be handled - 
* Synchronous errors. 
* Asynchronous errors.

The DPC++ program uses a try{...}catch statement for handling exceptions thrown by the runtime in the host CPU (host code exceptions) including DPC++ synchronous exceptions. 

On the other hand, asynchronous exception handling is achieved by creating an error handler object, which is then associated with a device.  

In this material, only synchronous error handling is considered. If you wish to see how asynchronous errors are handled, see the source files in this [project](https://github.com/olutosinbanjo/oneMKL_getrs).

```c++

#include <CL/sycl.hpp>

using namespace sycl; 

// can also use: using namespace cl::sycl; 

int main()
{
   try{
        // variable declaration

        // compute something 

   }catch{exception e};

   return 0;
}

```
## Device Management

## Memory and Data Management

## 4.3 Compiling and executing a DPC++ program

A DPC++ source file is saved with a C++ extension - for example hello.cpp, hello.cc. 

It is compiled with `dpcpp` compiler - `dpcpp -o object_file source_file`

The following DPC++ optimizations are available to use when compiling a DPC++ program - `-fsycl -fsycl-device-code-split=per_kernel`

A simple makefile for compiling a DPC++ program can be written as follows:
    
```c++
         COMPILER = dpcpp
         DPC_OPTIMIZATION = -fsycl -fsycl-device-code-split=per_kernel

         OBJECT_FILE = hello
         SOURCE_FILE = hello.cpp
         
         build:
               $(COMPILER) $(DPC_OPTIMIZATION) -o $(OBJECT_FILE) $(SOURCE_FILE)

         clean:
               rm -i $(OBJECT_FILE)            
```
To execute a DPC++ program, the source file is compiled and the object file is then executed by entering `./OBJECT_FILE` in a command line.
