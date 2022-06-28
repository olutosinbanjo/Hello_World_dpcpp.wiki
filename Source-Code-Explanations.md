# 5.0. src/usm_hello_world.cpp

In this program, we make use of two dynamically allocated arrays, a and b, the sender and receiver array respectively.

On a selected device, the value of the sender array is copied into the receiver array. 

Finally, the value of the receiver array is printed on the host. 

Let's get into talking about the code line-by-line.


## 5.1. Preprocessor directives 

**Lines 15 - 17 :**

```c++ 
#include <CL/sycl.hpp>

#define N 12

```

**Line 15 :**  Contains the inclusion of the SYCL header file which controls every SYCL constructs in the program. One, might wonder why I do not explicitly include the standard c++ library for input and output (since the value of the receiver array will be outputted). This is because, the `CL/sycl.hpp` header includes other header files too; so, by including it, we get all of the additional header files it includes.

**Line 17 :** This is the size of the dynamically allocated array; it is defined using a macro. Any occurrence of the identifier, `N` in the `main` function is actively replaced by the constant value `12`. <!-- and it belongs to the global scope.--> 

## 5.2. Namespace

It is best practice to use explicit namespace prefixes to access identifiers defined in a namespace; so I do not include the directive statement `using namespace sycl` 

## 5.3. main function

**Lines 19 - 95 :**  Is a collection of statements that make up the main function.

**Lines 21 - 92 :**  The try{}catch{} block is a synchronous error handler; it catches host program related errors. (I do not create a user-defined object for device errors in this program). If you would like to see an instance of asynchronous error handling see this [project on tridiagonal solvers with oneMKL getrs()](https://github.com/olutosinbanjo/oneMKL_getrs).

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