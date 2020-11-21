There are several main data structures in our simulator, the processors, the processes, and the queues. Below you will find an explanation of the main data structures in our simulator.

Processor:
* We have made our processor a Process queue, we did this so we can easily edit the size and the requirements each processor has.

Process:

 We have made our process into an object. Our process object contains:
* Integer for ID and Memory requirement
* A long long integer for our burst time, arrival time, and end time of the process. We did this so, we won't have to worry about a process having requiring more memory to store one of these variables.

Queues:
* We are going to have multiple queues, most likely multiple process queues when implementing FIFO and Next-Fit.
* We are going to be using multiple queues because for us, they're easy to work with and have proven to be very effective.