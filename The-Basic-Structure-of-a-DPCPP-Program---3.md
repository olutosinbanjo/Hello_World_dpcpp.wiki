## 4.8. Error handling

In DPC++ two kinds of exceptions otherwise referred to as errors can be handled - 

* Synchronous errors - Errors that occur as the host program executes an operation, such as an API call or object constructor.
* Asynchronous errors - Errors that occur on a device or when trying to launch work on a device.

For synchronous errors, DPC++ uses the C++ exception handling mechanism - a try{...}catch statement for handling exceptions thrown by the runtime in the host CPU - host code exceptions (including DPC++ synchronous exceptions). 

On the other hand, asynchronous exception handling is achieved by creating an error handler object, which is then associated with a device. Because by the time an asynchronous error is detected, the host code has already moved on with its program execution. And since the try{...}catch mechanism detects host code exceptions, device code exceptions would be outside the scope of the mechanism. 


**NOTE:** Easy pointer for differentiating synchronous errors from asynchronous errors:
 * Synchronous error - host code error
 *  Asynchronous error - device code error 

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

## 4.9. Compiling and executing a DPC++ program

A DPC++ source file is a C++ source file. It is saved with a c++ extension - *.cpp, *.cc . 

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
