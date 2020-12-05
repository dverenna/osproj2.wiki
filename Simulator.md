There are several main data structures in our simulator, the processors, the processes, and the memory management. Below you will find an explanation of the main data structures in our simulator.

Processor:
* We have made our processor a Process queue, we did this so we can easily edit the memory that each processor has.

Process:
* We have made our process into an object. Our process object contains:
*     Integer for ID and Memory requirement
*     A long long integer for our burst time, arrival time, and end time of the process. We did this so, we won't have to worry about a process having 
      requiring more memory to store one of these variables.
*     We made our memory location an integer pointer, so we can easily locate our process in our processors and in our memory.  

Memory Management:
* To manage our memory we decided to use a linked list of nodes.
* Within the nodes contained the process ID, memory requirements, arrival time, end time, and burst time.
* Within our linked list we made our front and tail buffers with the memory ending at 0 and the maximum memory.
* We also used a map with a key as the process ID (integer) and Boolean to tell if a process has been swapped off once. 
* Once a map key (process ID) resulted in a Boolean that was true, we then told the program to reject the process.

Since we have given a general description of our main data structures, we are going to move onto pieces of functionality.


