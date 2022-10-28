# 5.0. src/hello_world_usm.cpp

**NOTE:** To read this page, it is advisable to have another window linking the source codes opened. 
You can find the source code [here](https://github.com/olutosinbanjo/Hello_World_dpcpp/blob/727a4c955257ef5a988aec3bd58fb08524ea5299/src/hello_world_usm.cpp).

This first program illustrates homogeneous programming and makes use of the unified shared memory (usm) style for data and memory management. It illustrates one, 1, of the three, 3, modes of usm memory allocation - `malloc_shared`. It features two dynamically allocated arrays, a and b, the sender and receiver array respectively.

On a selected device, the data of the sender array is copied into the receiver array using the assignment operator, =. 

Finally, the data of the receiver array is printed on the host device. 


# 5.1. Preprocessor directives

* THE SYCL HEADER FILE

```c++ 
#include <CL/sycl.hpp>

```

**Line 30 :**  Contains the inclusion of the SYCL header file which controls every SYCL constructs in the program. One, might wonder why I do not explicitly include the standard c++ library (iostream) for input and output (since the value of the receiver array will be outputted). This is because, the `CL/sycl.hpp` header includes other c++ header files (remember dpc++ is based on c++); so, by including it, we get all of the additional c++ header files it includes.

# 5.2. The main function

**Lines 33 - 128 :** Is a collection of statements that make up the main function.

## 5.2.1. Error Handling

**Lines 34 - 126 :** This is the try{}catch{} block for catching both synchronous and asynchronous errors. The synchronous error handler is given from lines 34 - 126, it catches host program related errors, while the asynchronous error handler is a user-defined object and is given from lines 40 - 49, and it catches device related errors. 

* Synchronous error handler

```c++

try{
     ...

}catch(sycl::exception const &e) {
                std::cout << "Unexpected exception caught during synchronous operation:\n" << e.what() << std::endl;
                std::terminate();
```

* Asynchronous error handler

```c++

 auto async_error_handler = [&] (sycl::exception_list exceptions) {
		        for (auto const& e : exceptions) {
			        try{
				        std::rethrow_exception(e);
			        } catch(sycl::exception const& e) {
				std::cout << "Unexpected exception caught during asynchronous operation:\n" << e.what() << std::endl;
				std::terminate();
			        }
		        }
	        }; 
```

## 5.2.2. Device Selection and Information 

**Line 52:** This line selects a gpu device using the queue mechanism (A queue is created to select the gpu device on which the copy will be performed on). Notice also the inclusion of the asynchronous error handler object. 

```c++
        // select device
	sycl::queue queue_device{sycl::gpu_selector(), async_error_handler};
```

**Lines 55 - 57:** This line outputs the gpu device information.

```c++
          std::cout << "DEVICE = "
          << queue_device.get_device().get_info<sycl::info::device::name>()
          << '\n' << std::endl;
```

## 5.2.3. Setting Up Host Storage 

Recall: The host code is the driver code for the device code.

**Line 37:** This is the size of the dynamically allocated arrays a and b, respectively.

**Lines 60 - 61:** Arrays a and b (The sender and receiver array), are one dimensional arrays allocated dynamically on the gpu device using malloc_shared. The implication of using the malloc_shared as opposed to malloc_device and malloc_host here is that the allocated memory is shared and accessible by the device and host. So, there would be no need for an explicit memory copy operation from the device to the host when computation on the device is finished.

```c++
        // dynamically allocate arrays
        char *a = sycl::malloc_shared<char>(N , queue_device);
	char *b = sycl::malloc_shared<char>(N , queue_device);
```

**Lines 66 - 80:**  This part of the program performs a null array check on the host device. If memory allocated is not empty, it sets the allocated memory to zeroes on the device, since memory allocated by malloc is filled with garbage value. The .wait() method is a coarse-grained synchronization method, ensuring that .memset() completes its action.

```c++
               if(a != NULL){
                queue_device.memset(a, 0, N).wait();
                }else{
                        std::cout << "Could not allocate memory!\n" << std::endl;
                        std::cout << "Array a is NULL! Exiting...\n" << std::endl;
                        exit(EXIT_FAILURE);
                }

                if(b != NULL){
                queue_device.memset(b, 0, N).wait();
                }else{
                        std::cout << "Could not allocate memory!\n" << std::endl;
                        std::cout << "Array b is NULL! Exiting...\n" << std::endl;
                        exit(EXIT_FAILURE);
                }

```

**Lines 83 - 97:** This part of the program is a simple for loop for filling the sender array, a, with the string characters *Hello World!*.

```c++
                for(int i = 0; i < N; i++)
                {
                        a[0] = 'H';
                        a[1] = 'e';
                        a[2] = 'l';
                        a[3] = 'l';
                        a[4] = 'o';
                        a[5] = ' ';
                        a[6] = 'W';
                        a[7] = 'o';
                        a[8] = 'r';
                        a[9] = 'l';
                        a[10] = 'd';
                        a[11] = '!';
                }
```

## 5.2.4. Device Code Computation 

**Lines 100 - 108:** This part of the program is where the code execution control is transferred to the device. Let's break things down - 
```c++
               // define kernel to do array copy on selected device
                sycl::range<1> size{N};
                {
                        queue_device.submit([&] (sycl::handler &h) {
                                h.parallel_for(size, [=](sycl::id<1> idx) {
                                        int i = idx[0];
                                        b[i] = a[i];
                                        });
                                }).wait();
                }
``` 

* Data size - The `sycl::range<>` in **line 100** is used to define the size of work to be done in the kernel code. The style in which it is used to encapsulate the device code is not a compulsory style; the device code can otherwise be written as - 

```c++
 queue_device.submit([&] (sycl::handler &h) {
         h.parallel_for(N, [=](sycl::id<1> idx) {
              int i = idx[0];
              b[i] = a[i];
              });
 }).wait();
```
as well as:

```c++
 queue_device.submit([&] (sycl::handler &h) {
         h.parallel_for(sycl::range(N), [=](sycl::id<1> idx) {
              int i = idx[0];
              b[i] = a[i];
              });
 }).wait();
```

and even :

```c++
 queue_device.submit([&] (sycl::handler &h) {
         h.parallel_for(sycl::range<1> {N}, [=](sycl::id<1> idx) {
              int i = idx[0];
              b[i] = a[i];
              });
 }).wait();
```

Depending on the programming style preferred.

* Creating a command group handler - **Line 102:** For encapsulating all actions (kernel lauches, data dependencies, explicit memory operations: update_host, fill, copy) to be performed by the device. A command group is useful for preventing data race conditions as it helps the device know the correct order of code execution.

The command group in this code, has exactly one, 1, action in it - a kernel launch, given in line 103.
 
```c++
     queue_device.submit([&] (sycl::handler &h) 
```

* DPC++ Device Code - The device code starts just after the command group handler creation, line 103 and ends at line 106. A coarse-grain synchronization method `.wait()` is used to ensure actions in the device code are completed. The device code in this program has only one, 1, action - the kernel launch in line 103 which contains the kernel code in lines 104 - 105.

* DPC++ Kernel - **Line 103** is the start of a DPC++ kernel (the kernel launch); the kernel is expressed as a `Basic data-parallel kernel` and represented as a `Lambda Expression`. The method used in distribution of work (data) is the `parallel-for` method. 
```c++
  h.parallel_for(size, [=](sycl::id<1> idx) {
```

* Kernel Code - **Lines 104 - 105** represent the kernel code (device code). This code does a simple computation - Copy the content of the sender array, a, to the receiving array, b.
```c++
 int i = idx[0];
 b[i] = a[i];
```

## 5.2.5. Accessing Device Data On Host Device 

The memory allocated for the receiving array is done with `malloc_shared`; this type of memory is shared and accessible by the device and host. Therefore, data stored in the receiving array can be accessed directly from the host as shown in **lines 112 - 115**

```c++
    for(int i = 0; i < N; i++)
    {
         std::cout << b[i];
    }
```

## 5.2.6. Freeing Allocated Memory 

**Lines 118 - 120** frees memory allocated to both the sender array, a, and receiving array, b.

```c++
    // free allocated memory
    sycl::free(a, queue_device);
    sycl::free(b, queue_device);
```

# 5.3. Expected Result

```
DEVICE = Intel(R) UHD Graphics P630 [0x3e96]

Hello World!
```






