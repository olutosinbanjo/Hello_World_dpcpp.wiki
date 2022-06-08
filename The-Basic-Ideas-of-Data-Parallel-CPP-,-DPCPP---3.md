# 4.0. Basic structure of a DPC++ program

DPC++ addresses problems that can be expressed as a data parallel computation. So, when we study how to use DPC++, we are studying how to efficiently solve a data-parallel problem with DPC++ programming.

DPC++ is especially adapted for heterogeneous computing systems - a suite of processor architectures used to execute an application. Examples of processor architecture could be a mix of CPUs, GPUs, FPGAs, (Field Programmable Gate Arrays), DSPs (Digital Signal Processors), ASICs (Application-Specific Integrated Circuits), and AI chips (graph, neuromorphic, e.t.c.).

In this section, we look at the basic structure of a DPC++ program.
 
## 4.1. Header File and namespace

As of now, the feature specifications in DPC++ are based on SYCL* 2020 and SYCL *1.2.1. In a DPC++ program, the header file is `<CL/sycl.hpp>`, which must be included at the beginning of any DPC++ source file to include all SYCL constructs in the file. <!--It contains the functions, data type and macros used in DPC++. -->

Furthermore, DPC++/SYCL* 2020 uses the `sycl` namespace (DPC++/SYCL* 1.2.1 uses `cl::sycl`). To avoid repetitive use of the namespace throughout a program, the directive `using` can be used to specify what namespace to use. This is however optional. <!--For beginners, I will advise not including the use of a namespace; why ? For familiarity of identifiers associated with the namespace.-->

<!--(For the codes used in this material, I have intentionally not used the line *using namespace*, I instead, chose to verbosely called all functions in the DPC++ with cl::sycl::...I also made use of the SYCL* 1.2.1 support, feel free to try it with the SYCL* 2020 support).-->

```c++

#include <CL/sycl.hpp>

using namespace sycl;

// can also use: using namespace cl::sycl; 

```

## 4.2. Host code and Device Code

A DPC++ program typically contains a *host code* and a *device code*. Earlier, we have learnt that "DPC++ is especially adapted for heterogeneous computing systems - a suite of processor architectures used to execute an application".

In the example of a heterogeneous system having CPU-GPU architectures, the CPU is the host while the GPU is the device, therefore, any code running on the CPU is called the host code, while any code running on the GPU is called the device code. 

Thus far, in heterogeneous systems, the host is always the CPU, and devices are co-processors (such as - GPU, FPGA, e.t.c) which need the host in order to do work (computation). In an heterogeneous code the host offloads (or - transfers, submits) specific code to the device, hence, the host code is the driver code of the device code.

## 4.3. Synchronous and Asynchronous Program Execution

An heterogeneous application executing on a heterogeneous system is always initialized by the host. Synchronous program execution refers to the host side program execution; whereas asynchronous program execution refers to the device side program execution.

In a DPC++ program, the host code runs synchronously from the device code; it runs sequentially; it is the driver code of the device code - responsible for offloading (or - transferring, submitting) work to the device, and keeps going before the submitted work is started on a device. This makes the execution on devices is asynchronous to host program execution (however, the programmer can always explicitly tie the host and device program together. But, keeping all devices active is an important criteria to high performance in any system having multiple devices. So tying host and device code execution together, might not be the most brilliant idea.

The device code on the other hand runs asynchronously from the host code; it executes kernels and other actions on devices when the necessary dependences are met. Whatever program that is executed on the device is asynchronous to the host code, thus, to access device data on the host, a blocking mechanism like the `sycl::host_accessor`, a `queue.memcpy` is called for all enqueued kernels (device codes).

## 4.4. Error handling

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
## 4.3. Device Management

DPC++ is a programming model that targets both homogeneous and heterogeneous systems (also processors). 

Homogeneous systems employ the use of a single kind of architecture, for example - CPU, GPU, FPGA, AI ASICs, e.t.c; whereas, heterogeneous systems employ the use of multiple architectures, for example - CPU-GPU, CPU-FPGA, CPU-GPU-FPGA, integrated graphics, integrated FPGA's, e.t.c

Device management comes in handy when dealing with heterogeneous systems - where there is a need to write architecture specific code. DPC++ makes this easy by allowing the single source code files - device and host code can be written in the same file. 

As a way of handling device-code (also architecture-code) mapping, DPC++ uses `queues`. *Queues* are device-code managers, they are used to specify on what device a code should run. They encapsulate device specific codes. Codes could be computation, data accesses, as we would soon see. To be able to use queues in dpc++ one must know the following :

1. The use of device selection with `sycl::queue queue_device{sycl::device_selector{}}`.

* `sycl::queue` is the queue class in the sycl namespace;

* `queue_device` is a user defined object (it can be anything - queue_cpu, queue_gpu, cpu, gpu), a type of `sycl::queue` to be used throughout the program when referring to a selected device. For example executing a particular section of code on the selected device - this is done by submitting the code to the queue using `queue.submit()`

* `sycl::device_selector{}` is the device class in the sycl namespace. `device` can be `default`, `cpu`, `gpu`, `accelerator`, INTEL::fpga_selector, depending on what device a code is to run.

* The information about the device on which a specific code is run can be obtained using the `get_info` member function.

2. Queues can only be mapped to a single device at a time. That is, one queue per device.

3. Multiple queues can be created for multiple devices in a single source file.

4. Multiple different queues can be created for a single device. The codes submitted to the different queues for a single device are aggregated and performed on the device.

```c++

#include <CL/sycl.hpp>

using namespace sycl; 

// can also use: using namespace cl::sycl; 

int main()
{
   try{
        // variable declaration

        // device selection
        queue queue_cpu{host_selector{}};
        queue queue_gpu{{gpu_selector}};

        // print device information
        std::cout << "DEVICE A = "
                  << queue_cpu.get_device().get_info<sycl::info::device::name>()
                  << "\n" << std::endl;

       std::cout << "DEVICE B = "
                  << queue_gpu.get_device().get_info<sycl::info::device::name>()
                  << "\n" << std::endl;

        // compute something 

   }catch{exception e};

   return 0;
}

```

## 4.4. Memory and Data Management

There are three methods for managing memory and data in DPC++ - 

1. Unified Shared Memory (USM) - pointer-based approach (like in C/C++) for dynamically allocated data. Memory can be allocated with -

* `malloc_host` : Memory allocated on host and accessible by host only.
* `malloc_device` : Memory allocated on device and accessible by device only.
* `malloc_shared` : Memory allocated on either host or device, shared by host and device and accessible by host and device.

2. Buffers - one-, two-, three- dimensional containers for data. Accessor objects are needed to access buffers in a DPC++ program. Daughter buffers (sub-buffers) can be created from parent buffers as a way of splitting data across multiple kernels.

3. Images - special type of buffer that provides extra functionality specific to image processing. 

## 4.5. Kernel-based programming

Since DPC++ is about writing data parallel codes for specific devices, programming in DPC++ is kernel based as opposed to loop based (seen in C/C++). A a kernel is not a loop and does not have iterations. In a kernel, a unit (single) computation is defined which can be executed by a number of instances which applies to different input data. A parallel kernel, executes multiple instances of the computation simultaneously. 

Kernels in DPC++ are codes for specific devices and are defined through calls to `parallel_for` or `single_task` method. They are designed to - 1. focus on the distribution of data and 2. focus on massively parallel computations, and as such features such as dynamic memory allocations, error/exception handling,  declaration of function pointers and static variables, runtime time information and dynamic polymorphism are not supported in kernel code. These features if used should be implemented outside the kernel code - on the host code. Read more [reference [2], page 14]. 


Furthermore, in DPC++, kernels can be expressed in three styles as well as represented in three ways:

*3 styles of expressing kernels:*  

* Basic data-parallel kernel - offers no control over low-level performance tuning features. Mapping of instances of input data (kernel instances) to hardware resources is implementation determined.

* ND-range (N-Dimensional range) data-parallel kernel - offers low-level performance tuning features. Offers more control for mapping of instances of input data to hardware resources.

* Hierarchical data-parallel kernel - an extension of the ND-range data-parallel kernel, it offers an alternative syntax to simplify the expression
of ND-range kernels using nested kernel constructs.

*3 ways of representing kernels:*  

* Kernels as Lambda Expressions;

* Kernels as Named Function Objects;

* Kernels written to support interoperability with other API's.

<!--Rather than computing using iterations for input data, instances of input data are used. -->

```c++

#include <CL/sycl.hpp>

using namespace sycl; 

int main()
{
   try{
        // variable declaration
        

        // device selection
        queue queue_cpu{host_selector{}};
        queue queue_gpu{{gpu_selector}};

        // print device information
        std::cout << "DEVICE A = "
                  << queue_cpu.get_device().get_info<sycl::info::device::name>()
                  << "\n" << std::endl;

        std::cout << "DEVICE B = "
                  << queue_gpu.get_device().get_info<sycl::info::device::name>()
                  << "\n" << std::endl;

       // allocate memory with Unified Shared Memory
       int *a = malloc_shared<int>(5 , queue_gpu);
       int *b = malloc_shared<int>(5 , queue_gpu);

        // This is a kernel - device specific code
        // A kernel is not a loop
        // multiple instances of i are executed simultaneously
        // instances of i applies to data in arrays a and b
       queue_gpu.submit([&] (handler &h) {
                        // start of kernel lambda expression
			h.parallel_for(5, [=](id<1> idx) {	
				int i = idx[0];
				// compute something with arrays a and b in parallel

				}
                        // end of kernel lambda expression
                        );
			}).wait();   // synchronization to ensure that the command group finishes execution

       // do something with array b on host

       //free allocated memory
      free(a, queue_gpu);
      free(b, queue_gpu);

   }catch{exception e};

   return 0;
}

```


## 4.6. Compiling and executing a DPC++ program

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
