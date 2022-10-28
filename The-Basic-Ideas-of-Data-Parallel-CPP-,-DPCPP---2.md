# 3.0. Hello World! from a parallel perspective - 1D-ARRAY COPY

**Hello World! = 'H' + 'e' + 'l' + 'l' + 'o' + ' ' + 'W' + 'o' + 'r' + 'l' + 'd' + '!'**

Hello World! is a string value made up of 12 characters as seen above. 

Criteria for parallelism in array copy - it can be done simultaneously.

## 3.1 🥳 A Fun Way of Explaining

🤓 **Assumptions:**
---

   1. Let position A represent a container having 12 boxes; each box has an inscription of the individual letters of the string value *Hello World!*; also, the arrangement of each box is in the same order as the string value *Hello World!*

   2. Let another position B represent a container 5cm away from position A.

   3. Let the moving distance from position A to position B and vice-versa be 1 unit of time (call this 1UT, if UT > 1 use UsT).

   4. Let any other task - shouting (SHT), waiting (WT), Idle (ID), take 1 unit of time respectively.

   5. Let the movement from position A to position B be called a **COPY**.

   6. Let the movement from position B to position A be called a **PICKUP*

🖊️ **Task**
---

   1. Assign, *n*, number of persons to move all boxes in position A to position B; at position B, the boxes will be in the same order as the string value *Hello World!*.

   2. If *n* > 1, let a leader be assigned, so that there is a team.

   3. If n == 1, at position B, let n shout *Hello World!* after arranging the boxes.

   4. If *n* > 1, at position B, on the call of the leader of the team, let the team after arranging the boxes shout *Hello World!*.


➕ Conditions 1: Starting Position = A and only one box can be moved at a time. 
---

Then:

  ✔️ If there is only 1 person, the task will take 12UsT for COPY + 11UsT for PICKUP + 1UT for WT + 1UT for SHT = 25 UsT.

  ✔️ If there are 6 persons, the task will take 2UsT for COPY + 1UT for PICKUP + 1UT for WT + 1UT for SHT = 5UsT.

        There would be no idle persons, 6 persons would be re-used twice. For the first copy time, 
        the 6 persons at position A move *Hello * to position B; for the pickup time, 
        the same 6 persons go back to position A and move *World!* to position B, 
        this gives rise to the second copy time. 

  ✔️ If there are 9 persons, the task will take 2UsT for COPY + 1UT for PICKUP + 1UT for ID + 1UT for WT + 1UT for SHT = 6UsT. 

       1 Unit of time for Idleness because 9 persons first move *Hello Wor* to position B (first copy time) 
       and then 6 persons wait at position B (idle time), while 3 persons go back to position A (pickup time) 
       to pickup *ld!* and then move *ld!* to position B (second copy time).

  ✔️ If there are 12 persons, the task will take 1UT for COPY + 1UT for WT + 1UT for SHT = 3UsT.



➕ **Condition 2 : Starting Position = A and two boxes can be moved at a time.**
---

Then:

  ✔️ If there is only 1 person, the task will take 6UsT for COPY + 5UsT for PICKUP + 1UT for WT + 1UT for SHT  = 13 UsT.

  ✔️ If there are 6 persons, the task will take 1UsT for COPY + 1UT for WT + 1UT for SHT = 3UsT.

  ✔️ If there are 9 persons, there are too many persons than required, so, select 6 persons. The task will take 3UsT.

  ✔️ If there are 12 persons, there are too many persons than required, so, select 6 persons. The task will take 3UsT.


📝 **What we should learn**
---
   1. The ideas in this example can be applied to parallelism.

   2. The more the persons the lesser amount of time it takes to complete the task. 
   
> Persons here represent resources in parallel computing systems - CPU cores, GPU cores, heterogeneous processors, e,t,c.

   3. The assignment of a leader if n > 1 ensures coordination of the team. The leader ensures that every member of the team must get to position B, before calling on the team to shout *Hello World!*
   
> In parallel computing, this is synchronization method. Synchronization is usually performed by designated clauses, for example - ".wait( )" in DPC++, "#pragma omp barrier" in OpenMP, e.t.c. 

   4. Idleness of resources adds an additional cost to task completion time. We see this in Condition 1, when 9 persons are used. 
      From position A, 9 persons move *Hello Wor* to position B; 6 persons wait at position B (Idleness), while 3 persons return to position A, to move *ld!* to position B.
     
> In parallel computing, overcoming idleness, that is, getting every resource to always have a task to perform increases performance.


## 3.2. 💻 A Computational Way of Explaining

<!-- 
**Thread level parallelism**

<p align="center">
  
  <img width="" src="https://github.com/olutosinbanjo/Hello_World_dpcpp/blob/19da242acc8d01fe25253882bbb1332f7d3e0475/images/Screenshot%20(607).png" alt="Hello World!">
       
</p>

From the image shown above,

Assumption:

The computation is performed on a single processor with 12 cores (threads)

Now, 

    Let the total number of string value = _n_

    Let,

    i = index of iterations, which is greater than or equal to _n_.
        Therefore, i = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12}
    
    A = The source container of the individual string values.
    
    B = The destination container of the copied individual string values.
    
    x = Team of threads. The total number of threads = 12, which in the illustration above, is equal to the number of individual string values, so that each iteration is assigned to each thread.
        
        The threads are carriers of the iteration index, which in turn are readers of the string values stored in source container A.
    
    y = Timing of thread finishes in an arbitrary unit of time (UT) to indicate that the threads advance towards the end of the parallel region at different times such that 1 = first thread to finish, 5 = 5th thread to finish, and so on. (However, the time difference between the threads finishes might be negligible - e.g - first thread finish = 0.000050UT, second thread finish = 0.000051UT, third thread finish = 0.000056UT e.t.c.). 
    
    Grey box = Parallel region
    
    Black box = sequential region
    
    red line = wait line between the Grey box and the black box
  

📝 **What we should learn**
---

  1. The total number of threads = 12, which in the illustration above, is equal to the number of individual string values, so that each iteration
  is assigned to each thread. The array copy can be performed simultaneously.
  
  > In parallel computing, this is called multithreading - also known as thread-level parallelism; it a form of parallelism achieved by utilizing more than one thread. Examples of processors that can achieved thread-level parallelism - Single processor with multiple cores, multiple processors with multiple cores.
  
  2. The threads are carriers of the iteration index, which in turn are readers of the string values stored in source container A.
  
  <!-- Readers - what helps us access the individual elements in the array-->

  <!-- 3. The red line ensures that all threads finish their assigned task before exiting the parallel region so that the required output is correct. Another way of explaining it is that - any thread must stop at the red line and wait for other threads to reach the red line. -->

  <!-- > In parallel computing, this is a type of synchronization. --> 
    
   
**Data Parallelism**
---

Data parallelism a form of parallelism that focuses on the distribution of data across different computational resources (- nodes, processors) and the simultaneous execution of the same set of operations on the distributed data across different computational resources.

For example:

**1.**
       Task: sum all elements in A

       A = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

       computational node = 5;

       Step 1 = Divide A into *n* number of chunks:

       A1 = [1, 2]; A2 = [3, 4]; A3 = [5, 6], A4 = [7, 8], A5 = [9, 10]

       step 2 = Distribute sub-divided data across computational nodes:

       node 1 = A1; node 2 = A2, node 3 = A3, node 4 = A4, node 5 = A5

       step 3 = perform sum computation:
 
       node 1 = sum[1, 2]; node 2 = sum[3, 4], node 3 = sum[5, 6], node 4 = sum[7, 8], node 5 = sum[9, 10]

       From above, we see that every node can execute the sum computation simultaneously (this is a parallel computation):

       node 1 = 3, node 2 = 7, node 3 = 11, node 4 = 15, node 5 = 19

       step 3: Get final sum - (this is a sequential computation)

       node 1 + node 2 + node 3 + node 4 + node 5 = 55


**2.** Task: copy a string array A into string array B ( string - Hello World!)

<p align = "center">

<img width = "" src="https://github.com/olutosinbanjo/Hello_World_dpcpp/blob/be3ef9440007b26e7162ed8878a772e6d661fdb7/images/Screenshot%20(623).png" alt="hello_world">

</p>

From the image above, 

In the *Parallel Execution Environment*, the iterations, i = [1,2,3,4,5,6,7,8,9,10,11,12], have been mapped to 12 computational nodes, thus we have 12 streams of data. Every stream simultaneously performs the same operation - a copy operation. 

The wait line, is a barrier, to ensure that any stream must stop at the barrier and wait for other streams to reach the barrier - this is called synchronization. Synchronization, in this example, ensures the correctness of data output outside the parallel execution environment.


**Recap: The following are the main ideas of data parallelism: **

✔️ A form of parallelism.

✔️ Data distribution - Efficiently dividing and mapping divided data to different computational resources.

✔️ Encapsulation of distributed data in a Parallel execution environment.

✔️ Simultaneously performing the same set of operations on the distributed data across each computational resource.
