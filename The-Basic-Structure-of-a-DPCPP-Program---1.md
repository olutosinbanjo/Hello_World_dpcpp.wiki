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

A DPC++ program typically contains a *host code* and a *device code* (also known as - kernel code : code specified for a device). Earlier, we have learnt that "DPC++ is especially adapted for heterogeneous computing systems - a suite of processor architectures used to execute an application".

In the example of a heterogeneous system having CPU-GPU architectures, the CPU is the host while the GPU is the device, therefore, any code running on the CPU is called the host code, while any code running on the GPU is called the device code. 

Thus far, in heterogeneous systems, the host is always the CPU, and devices are co-processors (such as - GPU, FPGA, DSP, ASIC, AI chip e.t.c) which need the host in order to do work (computation). In an heterogeneous code, the host offloads (or - transfers, submits) specific code to the device, hence, the host code is the driver code of the device code.

## 4.3. Offloading Code to A Device 

Offloading refers to the host transferring / submitting work to a device. Work submitted to a device is termed *device code*; in DPC++ (and in other offload accelerator languages such as OpenCL and CUDA) a device code is a kernel (another way of saying this is - a kernel code runs on a device); a kernel represents the parallel execution environment for the device code; it is defined through calls to `parallel_for` or `single_task` method. 

In DPC++, a `queue` is the mechanism by which an application directs work to a device; hence a host program will offload (direct) code to a device by the means of `queues`. A queue can perform two kind of tasks : 
* code execution
* memory operations 

Since, 
1. a queue is a mechanism for submitting code to a device
2. A device code is a kernel;

***We can say that a kernel is embedded into a queue or say that a kernel is wrapped by a queue***. 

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