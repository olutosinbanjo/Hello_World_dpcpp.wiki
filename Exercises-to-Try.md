# Exercises

These exercises should be done with the E-2176G processor available on the Intel DevCloud.

## 1. Vector Add 

Given vector A, [1, 2, 3, 4, 5] and another vector B, [6, 7, 8, 9, 10] as well as a result vector C, [     ]. 

Using a Unified Shared Memory approach, write a DPC++ kernel to add vectors A and B and store the result in vector C.

Print the result of vector C on the host device.

* **Memory Allocation Rules:**

Try to write separate programs using the following memory allocation rules - 

1. Vector A = malloc_shared, Vector B = malloc_shared, Vector C = malloc_shared

* Expected output:

```
DEVICE = Intel(R) UHD Graphics P630 [0x3e96]

This is a vector addition program with DPC++

The result is c, = [  7, 9, 11, 13, 15 ]
```

2. Vector A = malloc_host, Vector B = malloc_host, Vector C = malloc_host

* Expected output:

```
DEVICE = Intel(R) Xeon(R) E-2146G CPU @ 3.50GHz

This is a vector addition program with DPC++

The result is c, = [  7, 9, 11, 13, 15 ]
```

3. Vector A = malloc_host, vector B = malloc_host, vector C = malloc_device (hint: you will need another vector to access result c on the host device).

* Expected output:

```
HOST DEVICE = Intel(R) Xeon(R) E-2146G CPU @ 3.50GHz

GPU DEVICE = Intel(R) UHD Graphics P630 [0x3e96]

This is a vector addition program with DPC++

The result is, c = [ 7 9 11 13 15 ]

```


## 2. Vector Multiply

Given vector A, [1, 2, 3, 4, 5] and another vector B, [6, 7, 8, 9, 10] as well as a result vector C, [     ]. 

Using a Buffer approach, write a DPC++ kernel to add vectors A and B and store the result in vector C. 
**(You can create buffer from pointer data or std::vector)**.

Print the result of vector C on the host device.

This is a vector multiplication program with DPC++

The result is c, = [ 6, 14, 24, 36, 50 ]

* **Data Access Modes**:

Vector A = read mode

Vector B = read mode

Vector C = write mode

* Expected output:

```
DEVICE = Intel(R) UHD Graphics P630 [0x3e96]

This is a vector addition program with DPC++

The result is, c = [ 6 14 24 36 50 ]
```

# In case you get stuck, Don't worry 🤓

In case you get stuck at a point during these exercises, check the exercise folder of this repository for the source codes corresponding to each instance - 

1. vector_add_instance1.cpp

2. vector_add_instance2.cpp

3. vector_add_instance3.cpp

4. vector_multiply_malloc.cpp (buffer created from pointer data)

5. vector_multiply_vector.cpp (buffer created from vector)