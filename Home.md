Basically, This project is a library for professional programmers. as a programmer, I have faced so many programming problem, where I felt so many problem is programming worlds are really repetitive. here term repetitive means the complete problem was not same to previous one but few subset of solution of that problem was same as this one.
like: IPC, MemoryManagement, Timer etc. both the problem's solution are(previously done and current one) solved with Interprocess communication and I wrote that IPC code twice and will also write in future if needed. and same for MemoryManagement and Timer.
so this is the repetitive task(code), we programmer usually do. so here i am writing a common generic library for linux platform programmers, which will provide you the all following sections:

## Inter Process Communication(IPC)
Inter Process Communication Scheduler shall provide communication among process running on single computer machine or different computer machine in reachable/connected network. this library shall be written in C/C++ programming language for Linux user.
this shall be library for linux C/C++ programmer, we are planning to provide all the following functionality to a programmer because as a programmer i have faced the requirement of this library.


## Memory Management System(MMS)
This MMS shall provide the functionality of allocating and deallocating memory for the programmer at run time. Apart from allocation and deallocation, this shall also take care of memory fragmentation. design section will cover more details.

## Garbage Collector(GC) 
Garbage collector shall collect the memory which is no more is in use by program.

## Timer Implementation(TIMER)
Basically, there are 2 types of timer supported by computer world 
1. which calculates the time taken by some task. like a task started a certain time and done in some time. so this type of time calculate the time taken by this task. basically the time difference.
2. second type of timer are those timer, which defines some time for each task and strict to finish that task in that time frame otherwise there is a failure in task.
so we will provide both timers in this lib.