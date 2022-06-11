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

Thus far, in heterogeneous systems, the host is always the CPU, and devices are co-processors (such as - GPU, FPGA, DSP, ASIC, AI chip e.t.c) which need the host in order to do work (computation). In an heterogeneous code, the host offloads (or - transfers, submits) specific code to the device, hence, the host code is the driver code of the device code.

## 4.3. Offloading Code to A Device 

Offloading refers to the host transferring / submitting work to a device. Work here refers to actions that have been requested by the host program to be done on a device. Work submitted to a device is termed *device code*; a device code can include different tasks : 1. A kernel code (computational work) 2. Data transfer task (such as a memory copy) 3. Other memory operations for more control in a program (such as data access specifications). 

In order to execute the tasks mentioned above, a mechanism that allows the host connect to the device is needed. This mechanism is a `queue`. In DPC++, a `queue` is the mechanism by which an application directs actions to a device; hence a host program will offload (direct) code to a device by the means of `queues`. As soon as the host submits the actions to the queue, it does not wait; it will continue to execute the program; while the device will execute the actions requested by the host via the `queue` asynchronously (more on this in the next section).

***Actions***

A `queue` can perform two kind of actions: 
* code execution - code encapsulated by a single_task or parallel_for or parallel_for_work_group method.
* memory operations - copy operations between host and devices, fill operations to initialize memory. It should be noted that memory operations are needed when we want more control in our programs.

***kernel and kernel code***

In DPC++ (and in other offload accelerator languages such as OpenCL and CUDA) any computational code that would run on a device is a kernel code (device codes for memory allocations should be stated before and after a kernel is invoked to ensure that kernels focus on massively parallel computations); a DPC++ kernel is a parallel execution environment for computational code executed on a device; it is defined through calls to `parallel_for` or `single_task` method. 

Since, 
1. a queue is a mechanism for submitting code to a device
2. A device code is a kernel;

***We can say that a kernel is embedded into a queue or say that a kernel is wrapped by a queue***. 

A `queue` can perform two kind of actions: 
* code execution - code encapsulated by a single_task or parallel_for or parallel_for_work_group method.
* memory operations - copy operations between host and devices, fill operations to initialize memory. It should be noted that memory operations are needed we want more control.

Since, 
1. a queue is a mechanism for submitting code to a device
2. A device code is a kernel;

***We can say that a kernel is embedded into a queue or say that a kernel is wrapped by a queue***. 

We will soon learn in greater detail that a heterogeneous application can have multiple kernels [section 4.7. kernel-based programming]; let us talk about a task-graph here. 
 
in this chapter, we will cover task graphs, the mechanism
that is used to run complex sequences of kernels correctly and efficiently.
There are two things that need sequencing in an application: kernels and
data movement. Task graphs are the mechanism that we use to achieve
proper sequencing

## 4.4. Synchronous and Asynchronous Program Execution

An heterogeneous application executing on a heterogeneous system is always initialized by the host. Synchronous program execution refers to the host side program execution; whereas asynchronous program execution refers to the device side program execution.

In a DPC++ program, the host code runs synchronously from the device code; it runs sequentially; it is the driver code of the device code - responsible for offloading (or - transferring, submitting) work to the device, and keeps going before the submitted work is started on a device. This makes the execution on devices is asynchronous to host program execution (however, the programmer can always explicitly tie the host and device program together. But, keeping all devices active is an important criteria for high performance (page 16, reference [2]). So tying host and device code execution together, might not be the most brilliant idea.

The device code on the other hand runs asynchronously from the host code; it executes kernels and other actions on devices when the necessary dependences are met. Whatever program that is executed on the device is asynchronous to the host code, thus, to access device data on the host, a blocking mechanism like the `sycl::host_accessor`, a `queue.memcpy` is called for all enqueued kernels (device codes).

## 4.5. Single Source

DPC++ eliminates the need to maintain separate code bases for host and device code respectively. A source file does not have to be divided into source file for host code and source file for device (kernel) code (it is also possible to divide, but there is no need to!).