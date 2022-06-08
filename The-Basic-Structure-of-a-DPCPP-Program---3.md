## 4.8. Compiling and executing a DPC++ program

A DPC++ source file is a C++ source file. It is saved with a c++ extension - *.cpp, *.cc . 

It is compiled with `dpcpp` compiler - `dpcpp -o object_file source_file`

The following DPC++ optimizations are available to use when compiling a DPC++ program - `-fsycl -fsycl-device-code-split=per_kernel`

A simple makefile for compiling a DPC++ program can be written as follows:
    
```c++

COMPILER = dpcpp
DPC_OPTIMIZATION = -fsycl -fsycl-device-code-split=per_kernel

OBJECT_FILE = hello
SOURCE_FILE = hello.cpp
         
build:
      $(COMPILER) $(DPC_OPTIMIZATION) -o $(OBJECT_FILE) $(SOURCE_FILE)

clean:
      rm -i $(OBJECT_FILE)  
          
```
To execute a DPC++ program, the source file is compiled and the object file is then executed by entering `./OBJECT_FILE` in a command line.
