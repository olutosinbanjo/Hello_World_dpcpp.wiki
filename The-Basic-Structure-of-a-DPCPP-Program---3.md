## 4.8. Error handling

In DPC++ two kinds of exceptions otherwise referred to as errors can be handled - 

* Synchronous errors - Errors that occur as the host program executes an operation, such as an API call or object constructor.
* Asynchronous errors - Errors that occur on a device or when trying to launch work on a device.

For synchronous errors, DPC++ uses the C++ exception handling mechanism - a try{...}catch statement for handling exceptions thrown by the runtime in the host CPU - host code exceptions (including DPC++ synchronous exceptions). 

On the other hand, asynchronous exception handling is achieved by creating an error handler object, which is then associated with a device. A user defined error handler object also uses the C++ try{...}catch mechanism.


**NOTE:** Easy pointer for differentiating synchronous errors from asynchronous errors:
 * Synchronous error - host code error
 *  Asynchronous error - device code error 

In this material, only synchronous error handling is considered. If you wish to see how asynchronous errors are handled, see the source files in this [project](https://github.com/olutosinbanjo/oneMKL_getrs).

```c++

#include <CL/sycl.hpp>

int main()
{

  // start of synchronous error hanlder
   try{
        // variable declaration
        ...

        // user defined asynchronous error handler
        auto async_error_handler = [&] (exception_list exceptions) {
          for (auto const& e : exceptions) {
			try{
				std::rethrow_exception(e);
			} catch(exception const e) {
				std::cout << "Unexpected exception caught during asynchronous operation:\n" << e.what() << std::endl;
			}
		}

        // device selection
        sycl::queue queue_cpu{sycl::host_selector(), async_error_handler};
        sycl::queue queue_gpu{{sycl::gpu_selector(), async_error_handler};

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

        /* *******************************************************
         * At this point code is offloaded to the device.
         * This is a queue;
         * a basic data-parallel kernel is embedded in a queue 
         * multiple instances of i are executed simultaneously
         * instances of i applies to data in arrays a and b
         *
         *********************************************************/

       // start of command group
       queue_gpu.submit([&] (handler &h) {
                        // This is the start of the DPC++ kernel
                        // start of device code
			h.parallel_for(5, [=](id<1> idx) {
                                // start of kernel code	
				int i = idx[0];
				// compute something with arrays a and b in parallel
                                ...
                                // end of kernel code
				});
                       // end of device code
                       // This is the end of the DPC++ kernel
			}).wait();   // coarse-grained synchronization to ensure that the command group finishes execution
     // end of command group


    // do something with array b on host
    ...

   //free allocated memory
   free(a, queue_gpu);
   free(b, queue_gpu);

   }catch{exception const e} {
      std::cout << "Unexpected exception caught during synchronous call to SYCL API:\n" << e.what() << std::endl;
   }
   // end of synchronous error handler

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
DPCPP_FLAGS = -fsycl -fsycl-device-code-split=per_kernel
# DPCPP_FLAG_UNNAMED_LAMBDA = -fsycl-unnamed-lambda

OBJECT_FILE = hello
SOURCE_FILE = hello.cpp
         
build:
      $(COMPILER) $(DPCPP_FLAGS) -o $(OBJECT_FILE) $(SOURCE_FILE)

clean:
      rm -i $(OBJECT_FILE)  
          
```
To execute a DPC++ program, the source file is compiled and the object file is then executed by entering `./OBJECT_FILE` in a command line.
