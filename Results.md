# Overview
  All results were done with a seed of 120420 (the due date for the project) on the same machine sequentially. The output of the program was then converted to a CSV file to make it more easily inspectable.

# Comparison of Total System Turnaround Time:

  Since the turnaround time is being measured in cycles rather than real time, the numbers are the same for all scenarios - with the exception of scenario 4 since processes 0 and 39 were skipped due to memory restrictions.

  ![Total Turnaround Time Per Scenario](https://user-images.githubusercontent.com/37427435/101234919-8dacc500-3691-11eb-8ec9-7b00696524d1.png)

# Comparison of Average Process Turnaround Time:

  Since the turnaround time is being measured in cycles rather than real time, the numbers are the same across scenarios - with the exception of scenario 4 since processes 0 and 39 were skipped due to memory restrictions.

  ![Average Turnaround Time Per Scenario](https://user-images.githubusercontent.com/37427435/101234922-97cec380-3691-11eb-9e1e-c5f065bfd030.png)

# Comparison of Average Wait Time:

  Since the wait time is being measured in cycles rather than real time, the numbers are the same independent of scenario - with the exception of scenario 4 since processes 0 and 39 were skipped due to memory restrictions. 

  ![Average Wait Time Per Scenario](https://user-images.githubusercontent.com/37427435/101234894-59390900-3691-11eb-96d9-e9aa57d997b5.png)

# Comparison of System Ordering:

* ## Scenario 1
  2, 1, 0, 6, 3, 5, 7, 4, 11, 12, 8, 10, 14, 9, 13, 17, 16, 15, 18, 19, 20, 23, 22, 21, 25, 26, 28, 30, 29, 32, 27, 31, 33, 24, 34, 39, 35, 36, 37
* ## Scenario 2
  2, 1, 0, 6 ,3, 5, 7, 4 ,11, 12, 8, 10, 14, 9, 13, 17, 16, 15, 18, 19, 20, 23, 22, 21, 25, 26, 28, 30, 29, 32, 27, 31, 33, 24, 34, 39, 35, 36, 37
* ## Scenario 3
  2, 1, 0, 6, 3, 5, 7, 4, 11, 12, 8, 10, 14, 9, 13, 17, 16, 15, 18, 19, 20, 23, 22, 21, 25, 26, 28, 30, 29, 32, 27, 31, 33, 24, 34, 39, 35, 36, 37
* ## Scenario 4
  7, 2, 1, 11, 12, 3, 10, 14, 13, 9, 16, 17, 15, 18, 19, 20, 23, 22, 25, 26, 21, 28, 30, 29, 32, 27, 31, 33, 24, 34, 35, 4, 6, 36, 39, 5 (0 and 39 were skipped)

* ## Analysis
  One important thing to note was that the ordering for scenarios 1, 2, and 3 were identical. This lines up with the graphs of turnaround and wait times above. This is mainly due to all the processes being scheduled by the same method (FIFO) and memory not being a concern for these processes. This is confirmed by the fact that scenario 4 has a drastically different ordering. This is due to both the removal of processes 0 and 39 due to memory constraints, and the fact that the way that the 1MB of memory was fragmented caused some processes to have precedence over others. For example, process 3 finishes after processes 7, 11, and 12, all of which it would normally have finished before if it weren't for the fragmentation due to process 1 and 2's large sizes.

# Comparison of Total Time in Nanoseconds:

* ## Scenario 1
  6326939 ns

* ## Scenario 2
  5168512 ns

* ## Scenario 3
  5077273 ns

* ## Scenario 4
  7110665 ns

* ## Analysis
  The total time in nanoseconds was surprising to us mainly because, at least with the seed we picked, our memory allocation strategy was faster than malloc(). In scenario 2 my_malloc() was 18.31% faster than malloc() and in scenario 3 my_malloc() was 19.76% faster than malloc(). This was most likely due to the small sizes of our processes allowing for my_malloc() to typically allocate space near, if not at, the very front of the memory list. This is apparent in Scenario 4 being 12.39% slower than malloc(). This decrease in speed compared to scenarios 2 and 3 can be attributed to the fact that not every process fit in at once and some processes had to be put back on the queue since the fragmentation made it so they were unable to be placed normally. 