# Exercises

These exercises should be done with the E-2176G processor available on the Intel DevCloud.

## 1. Vector Add 

Given vector A, [1, 2, 3, 4, 5] and another vector B, [6, 7, 8, 9, 10] as well as a result vector C, [     ]. 

Using a Unified Shared Memory approach, write a DPC++ kernel to add vectors A and B and store the result in vector C.

Print the result of vector C on the host device.

The printed statement should read : 

This is vector addition program with DPC++, A + B = C 

The result is C = [ 7, 9, 11, 13, 15]

* **Memory Allocation Rules:**

Try to write separate programs using the following memory allocation rules - 

1. Vector A = malloc_shared, Vector B = malloc_shared, Vector C = malloc_shared

2. Vector A = malloc_host, Vector B = malloc_host, Vector C = malloc_host

3. Vector A = malloc_host, vector B = malloc_host, vector C = malloc_device (hint: you will need another vector to access result C on the host device).


## 2. Vector Multiply

Given vector A, [1, 2, 3, 4, 5] and another vector B, [6, 7, 8, 9, 10] as well as a result vector C, [     ]. 

Using a Buffer approach, write a DPC++ kernel to add vectors A and B and store the result in vector C.

Print the result of vector C on the host device.

The printed statement should read : 

This is vector multiplication program with DPC++, A * B = C 

The result is C = [ 6, 14, 24, 36, 50]

* **Data Access Modes**:

Vector A = read mode

Vector B = read mode

Vector C = write mode

# In case you get stuck, Don't worry 🤓

In case you get stuck at a point during these exercises, check the exercise folder of this repository for the source codes corresponding to each instance - 

1. vector_add_instance1.cpp

2. vector_add_instance2.cpp

3. vector_add_instance3.cpp

4. vector_multiply.cpp