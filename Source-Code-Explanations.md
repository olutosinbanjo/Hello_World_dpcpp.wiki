# 5.0. src/usm_hello_world.cpp

This first program features two dynamically allocated arrays, a and b, the sender and receiver array respectively.

On a selected device, the value of the sender array is copied into the receiver array. 

Finally, the value of the receiver array is printed on the host. 


## 5.1. Preprocessor directives

* THE SYCL HEADER FILE

```c++ 
#include <CL/sycl.hpp>

```

**Line 30 :**  Contains the inclusion of the SYCL header file which controls every SYCL constructs in the program. One, might wonder why I do not explicitly include the standard c++ library for input and output (since the value of the receiver array will be outputted). This is because, the `CL/sycl.hpp` header includes other c++ header files (remember dpc++ is based on c++); so, by including it, we get all of the additional c++ header files it includes.

## 5.2. The main function

**Lines 33 - 128 :**  Is a collection of statements that make up the main function.

* ERROR HANDLING

**Lines 34 - 126 :**  This is the try{}catch{} block for catching both synchronous and asynchronous errors. The synchronous error handler is given from lines 123 - 126, it catches host program related errors, while the asynchronous error handler is a user-defined object and is given from lines 40 -49, and it catches device related errors. 

* DEVICE SELECTION AND INFORMATION

**Line 52: ** This line selects a gpu device using the queue mechanism. Notice also the inclusion of the asynchronous error handler object. 

**Lines 55 - 57: ** This line outputs the gpu device information.

* SETTING UP HOST STORAGE

**Line 37:** This is the size of the dynamically allocated arrays a and b.

**Line 25 :** A queue is created to select the gpu device on which the copy will be performed on.

```c++
        // select device
	sycl::queue queue_device{sycl::gpu_selector{}};
```

**Lines 28 - 29 :** The sender and receiver arrays are both allocated using `malloc_shared`. Here, memory is allocated on device, shared by host and device and accessible by host and device.

```c++
        // dynamically allocate arrays
        char *a = sycl::malloc_shared<char>(N , queue_device);
	char *b = sycl::malloc_shared<char>(N , queue_device);
```

**Lines : Null array check 

```c++
        // check null array
	if ( (a == NULL) || (b == NULL) ){
		std::cout << "Could not allocate memory\n!" << std::endl;
		std::cout << "NULL ARRAY FOUND IN main function()! Exiting...\n" << std::endl;
		exit(EXIT_FAILURE);
	}
```