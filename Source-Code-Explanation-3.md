# 9.0. src/hello_world_buffer.cpp

**NOTE:** To read this page, it is advisable to have another window linking the source codes opened. You can find the source code [here](https://github.com/olutosinbanjo/Hello_World_dpcpp/blob/727a4c955257ef5a988aec3bd58fb08524ea5299/src/hello_world_buffer.cpp).

This third program is the Buffer version of the first program explained (hello_world_usm.cpp). 

It illustrates homogeneous programming and makes use of the Buffer style for data and memory management. The buffer method for data and memory management is different from the unified shared memory method. In the former, data cannot be accessed directly from a buffer object except with the help of data accessor object, while in the latter, data can be accessed directly.

In this program, on the host device buffer objects are created from dynamically allocated arrays, host pointer a and host pointer b - the sender array and receiver array, respectively. Then on a selected device, data of the sender buffer object as well as the receiver buffer object is accessed with accessor objects. Furthermore, data in the sender accessor object is then copied into the receiver accessor object using the assignment operator, =. Finally, data of the receiver accessor object, is accessed via a host accessor and then printed on the host device. 

**See also [hello_world_buffer.cc](https://github.com/olutosinbanjo/Hello_World_dpcpp/blob/eaa135282096bbd99499f1ff82b65666d787055b/src/hello_world_buffer.cc), for instance of buffer objects created from statically allocated arrays.**

# 9.1. Preprocessor Directives

* THE SYCL HEADER FILE

```c++ 
#include <CL/sycl.hpp>

```

**Line 29 :**  Contains the inclusion of the SYCL header file which controls every SYCL constructs in the program. One, might wonder why I do not explicitly include the standard c++ library for input and output (since the value of the receiver array will be outputted). This is because, the `CL/sycl.hpp` header includes other c++ header files (remember dpc++ is based on c++); so, by including it, we get all of the additional c++ header files it includes.

# 9.2. The main Function

**Lines 32 - 144 :**  Is a collection of statements that make up the main function.

## 9.2.1. Error Handling

**Lines 34 - 141 :** This is the try{}catch{} block for catching both synchronous and asynchronous errors. The synchronous error handler is given from lines 34 - 141, it catches host program related errors, while the asynchronous error handler is a user-defined object and is given from lines 40 - 49, and it catches device related errors. 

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

## 9.2.2. Device Selection and Information 

**Line 52:** A queue is created to select the gpu device. Notice also the inclusion of the asynchronous error handler object. 

```c++
        // select device
	sycl::queue queue_device{sycl::gpu_selector(), async_error_handler};
```

**Lines 55 - 57:** Outputs the gpu device information.

```c++
          std::cout << "DEVICE = "
                    << queue_device.get_device().get_info<sycl::info::device::name>()
                    << '\n' << std::endl;
```

## 9.2.3. Setting Up Host Storage 

Recall: The host code is the driver code for the device code.

**Line 37:**  This is the size of the dynamically allocated arrays a, b and c.

**Lines 60 - 61:** Arrays a and b, (the sender and receiver array) are one dimensional arrays allocated dynamically on the host device. Buffers will be created from the pointer data, a and b.

```c++
        // dynamically allocate arrays
        char *a = (char*)malloc(N * sizeof(char));
	char *b = (char*)malloc(N * sizeof(char));
```

**Lines 66 - 80:**  This part of the program performs a null array check on arrays allocated on the host device. If memory allocated is not empty, it sets the allocated memory to zeroes on the host device, since memory allocated by malloc is filled with garbage value.

```c++
               if(a != NULL){
               memset(a, 0, N);
                }else{
                        std::cout << "Could not allocate memory!\n" << std::endl;
                        std::cout << "Array a is NULL! Exiting...\n" << std::endl;
                        exit(EXIT_FAILURE);
                }

                if(b != NULL){
                memset(b, 0, N);
                }else{
                        std::cout << "Could not allocate memory!\n" << std::endl;
                        std::cout << "Array b is NULL! Exiting...\n" << std::endl;
                        exit(EXIT_FAILURE);
                }
```

**Lines 83 - 97:** This part of the program is a simple for loop for filling the sender array, a with the string characters *Hello World!*.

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

## 9.2.4. Device Code Computation 

**Lines 101 - 110:** 1-dimensional buffers for data objects that needs to be used on the device are created from the host pointer data, a and b given in lines 60 and 61. The host pointer data a and b are passed to the buffer constructors and `sycl::range` is used to specify the size of the buffers, a_buffer and b_buffer.

Notice that I give 2 more ways of constructing buffers from the host pointer data. I would like to give the styles names - 

1. Pass and Inherit Style - As shown in lines 101, 102, 106, 107, the data types of the buffers are inherited from the host pointer data passed to the buffer constructors. 

2. Pass and Affirm Style - As shown in lines 109, 110, the data types of the buffers are affirmed, though same with the data types of the host pointer data passed to the buffer constructors.

**Lines 113 - 128:** This part of the program is where the code execution control is transferred to the device. Let's break things down - 
```c++
               // define kernel to do array copy on selected device
                sycl::range<1> size{N};
                {
                        queue_device.submit([&] (sycl::handler &h) {
                                // create buffer accessors
                                // data type of accessor is automatically inferred from type of buffer above
                                auto a_accessor = a_buffer.get_access<sycl::access::mode::read>(h);
                                auto b_accessor = b_buffer.get_access<sycl::access::mode::write>(h);
                                //accessors can also be defined like this - notice the difference
                                //sycl::accessor a_accessor(a_buffer, h, sycl::read_only);
                                //sycl::accessor b_accessor(b_buffer, h, sycl::write_only);
                                h.parallel_for(size, [=](sycl::id<1> idx) {
                                        int i = idx[0];
                                        b_accessor[i] = a_accessor[i];
                                        });
                                });
                }
``` 

* DATA SIZE- The `sycl::range<>` in **line 113** is used to define the size of work to be done in the kernel code. The style in which it is used to encapsulate the device code is not a compulsory style; the device code can otherwise be written as given in previous code explanations. 

* CREATING A COMMAND GROUP HANDLER - **Line 115:** A command group is useful for encapsulating all actions (kernel launches, data dependencies, explicit memory operations: update_host, fill, copy) to be performed by the device. A command group is useful for preventing data race conditions as it helps it helps the device know the correct order of code execution. 

The command group in this code, has exactly one, 3, actions in it - accessor creation for `a_buffer` data object, accessor creation for `b_buffer` data object and a kernel launch, given in lines 118, 119 and 123, respectively.

```c++
     queue_device.submit([&] (sycl::handler &h)    
```

* DPC++ DEVICE CODE - The device code starts just after the command group handler creation, line 116 and ends at line 126.  As mentioned, a buffer-accessor style programming handles synchronization automatically, therefore, I do not explicitly use a synchronization method to ensure actions in the device code are completed. The device code in this program has only one, 3, actions - 2 buffer accessor creations in **lines 118 and 119** and the kernel launch in line 123 which contains the kernel code in **lines 124 - 125**.

* CREATING BUFFER ACCESSORS - lines 118 - 119. Data stored in a buffer object cannot be accessed directly as in the case of unified memory approach. When working with buffers, we must create accessor objects that will allow us safely access data stored in a buffer. 

Accessors specify that a kernel will read or write to a buffer. The implication of this is that data must also be available on the device, if it is not, the runtime must move it there before the kernel is executed. In this program, arrays a and b, have been respectively allocated dynamically with `malloc`, so the runtime does not need to perform any extra data movement. However, the creation of the host data accessor (in line 132) requires the runtime to schedule a movement of buffer `b_buffer` back to the host before the accessor, `b_accessor` is available for use.

At this stage of explanation, I must also mention that a `buffer and an accessor programming style` can be used to have DPC++ manage data dependencies and waiting, in other words synchronization, automatically; in other words, a `buffer and an accessor programming style` provides implicit synchronization. Hence, using a synchronization method at the end of the device code is optional. But a synchronization method can still be used to enforce synchronization.

In this, program, since we are copying the data of `a_buffer` into `b_buffer`, the access modes of their respective accessors `a_accessor` and `b_accessor` are read and write. The runtime reads data from `a_accessor` object and then writes the data to `b_accessor` object.


```c++
    auto a_accessor = a_buffer.get_access<sycl::access::mode::read>(h);
    auto b_accessor = b_buffer.get_access<sycl::access::mode::write>(h); 
```
**Notice that I have also given an alternative way to declare accessors in lines 121 and 122.

* DPC++ KERNEL - **Line 123** is the start of a DPC++ kernel (the kernel launch); the kernel is expressed as a `Basic data-parallel kernel` and represented as a `Lambda Expression`. The method used in distribution of work (data) is the `parallel-for` method. 

```c++
  h.parallel_for(size, [=](sycl::id<1> idx) {
```

* KERNEL CODE - **Lines 124 - 126** represents the kernel code (device code). This code does a simple computation - Copy the content of the sender accessor, a_accessor, to the receiving accessor, b_accessor.
```c++
 int i = idx[0];
 b_accessor[i] = a_accessor[i];
```

## 9.2.5. Accessing Device Data On Host Device 

In Previous sections, we have already learnt that a buffer's object data cannot be directly accessed. An accessor object is required.

**Lines 132 - 139:** Now, you are about to find out something interesting - if a buffer was constructed from an existing host memory, there are two possibilities:

1. The original memory may contain the updated data.
(The original memory is the host memory. For our program, the original memories are sender array, b, and receiver array, b).

2. The original memory may not contain the updated data.

The implication of this for our program is that after we have created a host accessor object to access data stored in buffer, `b_buffer`, the final result can be obtained from the host pointer data - receiver array, b. 

```c++
     sycl::host_accessor B(b_buffer, sycl::read_only);

     //print receiver array on host
     for(int i = 0; i < N; i++)
     {
          std::cout << b[i];
     }
     std::cout << '\n';
```
**You can edit the program and see if you get the correct result with the host pointer data - receiver array, b (I obtained the right output).**

However, for safety, we should access the updated data with the `host_accessor` object and then print the result on the host device. Again, there is no need for using a synchronization method, we can safely rely on the implicit synchronization advantage offered by the `buffer-accessor programming style`.

```c++

     sycl::host_accessor B(b_buffer, sycl::read_only);

     //print array on host
     for(int i = 0; i < N; i++)
     {
          std::cout << B[i];
     }
     std::cout << '\n';
```

## 9.2.6. Freeing Allocated Memory 

**Lines 142 - 143** frees memory allocated to the host pointer data - sender array, a, and receiver array, b. Since, the program uses `malloc` for allocating memory dynamically, the `free` function associated with `malloc` is used to free the memory region / space of sender array, a, and receiver array, b

```c++
    // free allocated memory
    free(a);
    free(b);
```

# 9.3. Expected Result

```
DEVICE = Intel(R) UHD Graphics P630 [0x3e96]

Hello World!
```






