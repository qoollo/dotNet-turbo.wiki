Qoollo thread pool
===========

Thread pool is the container of threads that can perform a number of tasks placed to the queue by user.

The library contains 3 implementations of thread pools:

1. StaticThreadPool - thread pool where number of threads is given by user. This thread pool is ideal for the cases when you can predict the workload and calculate the optimal number of threads.
2. DynamicThreadPool - thread pool that automatically adjust the number of threads to increase the throughput.
3. SystemThreadPool - simple wrapper around system thread pool.


It is important to note that these thread pools are not guaranty to execute tasks in FIFO manner.


The main advantage of these custom thread pools is that you can isolate execution of some group of tasks in separate thread pool, so that they will not interfere with other code.


Usage sample:
```C#

```