In computing, virtual memory (also virtual storage) is a **_memory management technique_** that provides an "idealized abstraction of the storage resources that are actually available on a given machine" which "creates the illusion to users of a very large (main) memory."

Amount of RAM is not enough to run all of the programs that most users expect to run at once.With virtual memory, what the computer can do is look at RAM for areas that have not been used recently and copy them onto the hard disk. This frees up space in RAM to load the new application.

**Advantages:**

* More processes may be maintained in the main memory: Because we are going to load only some of the pages of any particular process, there is room for more processes. This leads to more efficient utilization of the processor because it is more likely that at least one of the more numerous processes will be in the ready state at any particular time.

* A process may be larger than all of main memory: One of the most fundamental restrictions in programming is lifted. A process larger than the main memory can be executed because of demand paging. The OS itself loads pages of a process in main memory as required.

* It allows greater multiprogramming levels by using less of the available (primary) memory for each process.

Read more:

https://www.geeksforgeeks.org/virtual-memory-operating-systems/

https://en.wikipedia.org/wiki/Virtual_memory

https://computer.howstuffworks.com/virtual-memory.htm