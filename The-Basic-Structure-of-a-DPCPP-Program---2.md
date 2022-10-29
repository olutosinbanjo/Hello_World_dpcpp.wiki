# 5.0 Basic Structure of a DPC++ Program - Part 2

Here we continue with the basic structure of a DPC++ Program.

## 5.1. Device Management

DPC++ is a programming model that targets both homogeneous and heterogeneous systems (also processors). 

Homogeneous systems employ the use of a single kind of architecture, for example - CPU, GPU, FPGA, AI ASICs, e.t.c; whereas, heterogeneous systems employ the use of multiple architectures, for example - CPU-GPU, CPU-FPGA, CPU-GPU-FPGA, integrated graphics, integrated FPGA's, e.t.c

Device management comes in handy when dealing with heterogeneous systems - where there is a need to write architecture specific code. DPC++ makes this easy by allowing the single source code files - device and host code can be written in the same file. 

As a way of handling device-code (also architecture-code) mapping, DPC++ uses `queues`. *Queues* are device-code managers, they are used to specify on what device a code should run. They encapsulate device specific codes. Codes could be computation, data accesses, as we would soon see. To be able to use queues in dpc++ one must know the following :

1. The use of device selection with `sycl::queue queue_device{sycl::device_selector()}`.

* `sycl::queue` is the queue class in the sycl namespace;

* `queue_device` is a user defined object (it can be anything - queue_cpu, queue_gpu, cpu, gpu), a type of `sycl::queue` to be used throughout the program when referring to a selected device. For example, executing a particular section of code on the selected device - this is done by submitting the code to the queue using `queue.submit()`

* `sycl::device_selector()` is the device class in the sycl namespace. `device` can be `default`, `cpu`, `gpu`, `accelerator`, INTEL::fpga_selector, depending on what device a code is to run on.

* The information about the device on which a specific code is run can be obtained using the `get_info` member function.

2. Queues can only be mapped to a single device at a time. That is, one queue per device.

3. Multiple queues can be created for multiple devices in a single source file.

4. Multiple different queues can be created for a single device. The codes submitted to the different queues for a single device are aggregated and performed on the device.

```c++

#include <CL/sycl.hpp>

// using namespace sycl;  // avoid this; 

int main()
{
        // variable declaration
        ...

        // device selection
        sycl::queue queue_cpu{sycl::host_selector()};
        sycl::queue queue_gpu{sycl::gpu_selector()};

        // print device information
        std::cout << "DEVICE A = "
                  << queue_cpu.get_device().get_info<sycl::info::device::name>()
                  << "\n" << std::endl;

       std::cout << "DEVICE B = "
                  << queue_gpu.get_device().get_info<sycl::info::device::name>()
                  << "\n" << std::endl;

        // compute something
        ...


   return 0;
}

```

## 5.2. Memory and Data Management

There are three methods for managing memory and data in DPC++ - 

1. Unified Shared Memory (USM) - pointer-based approach (like in C/C++) for dynamically allocated data. Memory can be allocated with -

* `malloc_host` : Memory allocated on host and accessible by host only.
* `malloc_device` : Memory allocated on device and accessible by device only.
* `malloc_shared` : Memory allocated on either host or device, shared by host and device and accessible by host and device.

2. Buffers - one-, two-, three- dimensional containers for data. Accessor objects are needed to access data stored in buffers in a DPC++ program. Daughter buffers (sub-buffers) can be created from parent buffers as a way of splitting data across multiple kernels. Access modes of buffer accessor objects are in three, 3, modes:

* `read` : Read-Only access.
* `write` : Write-Only access preserving previous contents.
* `read_write` : Read and Write access.

3. Images - special type of buffer that provides extra functionality specific to image processing. 

## 5.3. Kernel-Based Programming

Since DPC++ is about writing data parallel codes for specific devices, programming in DPC++ is kernel based as opposed to loop based (seen in C/C++). A kernel is not a loop and does not have iterations. In a kernel, a unit (single) computation is defined which can be executed by a number of instances which applies to different input data. A parallel kernel executes multiple instances of the computation simultaneously. 

Kernels in DPC++ are codes for specific devices and are defined through calls to `parallel_for`, `single_task` or `parallel_for_work_group` method. They are designed to - 1. focus on the distribution of data and 2. focus on massively parallel computations, and as such features such as dynamic memory allocations, error/exception handling, declaration of function pointers and static variables, runtime time information and dynamic polymorphism are not supported in kernel code. These features if used should be implemented outside the kernel code - in the host code. Read more [reference [2], page 14]. 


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

The codes in this material use kernels represented as lambda expressions. Dig deep about kernel representations in chapter 10, reference 2.

<!--Rather than computing using iterations for input data, instances of input data are used. -->


## 5.4. Synchronization

The aim of synchronization is to synergize device code with host code. Synchronization ensures that device data is available on host and also ensures correctness of output on host. In DPC++, synchronization of queue objects can be categorized under two methods:

* Coarse-grained method - The use of `wait()`, `wait_and_throw()`. These methods block execution until every submitted command group (submitted where ? To the device via the queue mechanism) has finished its task.

* Fine-grained method - The use of - `wait` on events; the static method `wait` on an events class, `sycl::host_accessors`, `use_mutex` when creating buffers.

*For more information, read pages 209 - 211 - reference [2]*. 

```c++

#include <CL/sycl.hpp>

int main()
{

        // variable declaration
        ...

        // device selection
        sycl::queue queue_cpu{sycl::host_selector()};
        sycl::queue queue_gpu{sycl::gpu_selector()};

        // print device information
        std::cout << "DEVICE A = "
                  << queue_cpu.get_device().get_info<sycl::info::device::name>()
                  << "\n" << std::endl;

        std::cout << "DEVICE B = "
                  << queue_gpu.get_device().get_info<sycl::info::device::name>()
                  << "\n" << std::endl;

       // allocate memory with Unified Shared Memory
       int *a = sycl::malloc_shared<int>(5 , queue_gpu);
       int *b = sycl::malloc_shared<int>(5 , queue_gpu);

        /* ******************************************************************
         * At this point, the host code transfers code execution to the device.
         * A basic data-parallel kernel is embedded in a queue. 
         * Multiple instances of i are executed simultaneously.
         * Instances of i applies to data in arrays, a and b, respectively.
         ********************************************************************/

       // start of command group
       queue_gpu.submit([&] (handler &h) {
                        // This is start of device code
                        // The device code has exactly one, 1, action - the kernel launch
                        // ...

                        // This is the start of the DPC++ kernel - the kernel launch
			h.parallel_for(5, [=](id<1> idx) {
                                // start of kernel code	
				int i = idx[0];
				// compute something with arrays a and b in parallel
                                ...
                                // end of the kernel code
				}); // This is the end of the DPC++ kernel

                       // This is the end of device code
			}).wait();   // coarse-grained synchronization to ensure that the command group finishes execution
     // end of command group

     // Host code

    // do something with array b on host
    ...

   //free allocated memory
    free(a, queue_gpu);
    free(b, queue_gpu);

   return 0;
}

```