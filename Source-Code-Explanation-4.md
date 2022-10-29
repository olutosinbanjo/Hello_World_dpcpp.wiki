# 10.0. src/hello_world_buffer2.cpp

**NOTE:** To read this page, it is advisable to have another window linking the source codes opened. You can find the source code [here](https://github.com/olutosinbanjo/Hello_World_dpcpp/blob/727a4c955257ef5a988aec3bd58fb08524ea5299/src/hello_world_buffer2.cpp).

Congratulations! This is the fourth and last study source code.

It is also the Buffer version of the first program explained (hello_world_usm.cpp). 

It illustrates homogenous programming and makes use of the Buffer style for data and memory management. 

In this program, on the host device buffer objects are created from std::vector data, vector a and vector b - the sender array and receiver array, respectively. Then on a selected device, data of the sender buffer object as well as the receiver buffer object is accessed with accessor objects. Furthermore, data in the sender accessor object is then copied into the receiver accessor object using the assignment operator, =. Finally, data of the receiver accessor object, is accessed via a host accessor and then printed on the host device.

# 10.1. Preprocessor Directives

* THE SYCL HEADER FILE

```c++ 
#include <CL/sycl.hpp>

```

**Line 30 :**  Contains the inclusion of the SYCL header file which controls every SYCL constructs in the program. One, might wonder why I do not explicitly include the standard c++ library for input and output (since the value of the receiver array will be outputted). This is because, the `CL/sycl.hpp` header includes other c++ header files (remember dpc++ is based on c++); so, by including it, we get all of the additional c++ header files it includes.

# 10.2. The main Function

**Lines 33 - 125 :**  Is a collection of statements that make up the main function.

## 10.2.1. Error Handling

**Lines 34 - 123 :** This is the try{}catch{} block for catching both synchronous and asynchronous errors. The synchronous error handler is given from lines 34 - 123, it catches host program related errors, while the asynchronous error handler is a user-defined object and is given from lines 40 - 49, and it catches device related errors. 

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

## 10.2.2. Device Selection and Information 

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

## 10.2.3. Setting Up Host Storage 

Recall: The host code is the driver code for the device code.

**Line 37:**  This is the size of the dynamically sized 1D-arrays - std::vectors a and b.
**std::vector - is a sequence container that encapsulates dynamic size arrays.**

**Lines 61 - 62:** Arrays a and b (the sender and receiver array) are one dimensional arrays allocated on the host device using std::vector. Buffers will be created from the vector data, `a.data()` and `b.data()`.

```c++
        std::vector<char> a(N);
	std::vector<char> b(N);
```

**Lines 65 - 73:**  This part of the program performs an empty check on the sender vector, a, allocated on the host device. If memory allocated is not empty, it is filled with the string values, `Hello World!`, otherwise, the program exists with a failure status.

**Lines 75 - 83:** This part of the program performs an empty check on the receiver vector, b, allocated on the host device. If memory allocated is not empty, it is filled with zeros, otherwise, the program exists with a failure status.

```c++
               if (a.empty() == false)
                {
                        a = {'H', 'e', 'l', 'l', 'o', ' ', 'W', 'o', 'r', 'l', 'd', '!'};
                }
                else{
                        std::cout << "Could not allocate memory to vector a\n" << std::endl;
                        std::cout << "NULL CONTAINER FOUND IN main function()! Exiting...\n" << std::endl;
                        exit(EXIT_FAILURE);
                }

                if (b.empty() == false)
                {
                        b = {0};
                }
                else{
                        std::cout << "Could not allocate memoryto vector b!\n" << std::endl;
                        std::cout << "NULL CONTAINER FOUND IN main function()! Exiting...\n" << std::endl;
                        exit(EXIT_FAILURE);
		}
```

## 10.2.4. Device Code Computation 

**Lines 87 - 88:** 1-dimensional buffers for data objects that needs to be used on the device are created from the vector data, a and b given in lines 61 and 62. The vector data, a.data() and b.data() are passed to the buffer constructors and `sycl::range` is used to specify the size of the buffers, a_buffer and b_buffer.

The `Pass and Inherit Style` as well as `Pass and Affirm Style` for constructing buffers discussed in Source Code Explanation 3, holds here.  

**Lines 91 - 106:** This part of the program is where the code execution control is transferred to the device. Let's break things down - 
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

* DATA SIZE - The `sycl::range<>` in **line 91** is used to define the size of work to be done in the kernel code. The style in which it is used to encapsulate the device code is not a compulsory style; the device code can otherwise be written as given in previous code explanations. 

* CREATING A COMMAND GROUP HANDLER - **Line 93:** A command group is useful for encapsulating all actions (kernel launches, data dependencies, explicit memory operations: update_host, fill, copy) to be performed by the device. A command group is useful for preventing data race conditions as it helps it helps the device know the correct order of code execution. 

The command group in this code, has exactly one, 3, actions in it - accessor creation for `a_buffer` data object, accessor creation for `b_buffer` data object and a kernel launch, given in lines 96, 97 and 101.

```c++
     queue_device.submit([&] (sycl::handler &h)    
```

* DPC++ DEVICE CODE - The device code starts just after the command group handler creation, line 94 and ends at line 104. As mentioned earlier, a buffer-accessor style programming handles synchronization automatically, therefore, I do not explicitly use a synchronization method to ensure actions in the device code are completed. The device code in this program has only one, 3, actions - 2 buffer accessor creations in **lines 96 and 97** and the kernel launch in line 101 which contains the kernel code in **lines 102 - 103**.

* CREATING BUFFER ACCESSORS - lines 96 - 97. Data stored in a buffer object cannot be accessed directly as in the case of unified memory approach. When working with buffers, we must create accessor objects that will allow us safely access data stored in a buffer. 

Accessors specify that a kernel will read or write to a buffer. The implication of this is that data must also be available on the device, if it is not, the runtime must move it there before the kernel is executed. In this program, 1D-arrays a and b, have been respectively allocated with `std::vector`, so the runtime does not need to perform any extra data movement. However, the creation of the host data accessor (in line 110) requires the runtime to schedule a movement of buffer `b_buffer` back to the host before the accessor, `b_accessor` is available for use.

At this stage of explanation, I must also mention that a `buffer and an accessor programming style` can be used to have DPC++ manage data dependencies and waiting, in other words synchronization, automatically; in other words, a `buffer and an accessor programming style` provides implicit synchronization. Hence, using a synchronization method at the end of the device code is optional. But a synchronization method can still be used to enforce synchronization.

In this, program, since we are copying the data of `a_buffer` into `b_buffer`, the access modes of their respective accessors `a_accessor` and `b_accessor` are read and write. The runtime reads data from `a_accessor` object and then writes the data to `b_accessor` object.


```c++
    auto a_accessor = a_buffer.get_access<sycl::access::mode::read>(h);
    auto b_accessor = b_buffer.get_access<sycl::access::mode::write>(h); 
```
**Notice that I have also given an alternative way to declare accessors in lines 99 and 100.**

* DPC++ Kernel - **Line 101** is the start of a DPC++ kernel (the kernel launch); the kernel is expressed as a `Basic data-parallel kernel` and represented as a `Lambda Expression`. The method used in distribution of work (data) is the `parallel-for` method. 

```c++
  h.parallel_for(size, [=](sycl::id<1> idx) {
```

* DPC++ KERNEL CODE - **Lines 102 - 103** represents the kernel code (device code). This code does a simple computation - Copy the content of the sender accessor, a_accessor, to the receiving accessor, b_accessor, using the assignment operator.
```c++
 int i = idx[0];
 b_accessor[i] = a_accessor[i];
```

## 10.2.5. Accessing Device Data On Host Device 

In Previous sections, we have already learnt that a buffer's object data cannot be directly accessed. An accessor object is required.

**Lines 110 - 117:** Now, you are about to find out something interesting - if a buffer was constructed from an existing host memory, there are two possibilities:

1. The original memory may contain the updated data.
(The original memory is the host memory. For our program, the original memories are sender array, std::vector b, and receiver array, std::vector b).

2. The original memory may not contain the updated data.

The implication of this for our program is that after we have created a host accessor object to access data stored in buffer, `b_buffer`, the final result can be obtained from the host pointer data - receiver array, std::vector b. 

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

# 10.3. Expected Result

```
DEVICE = Intel(R) UHD Graphics P630 [0x3e96]

Hello World!
```






