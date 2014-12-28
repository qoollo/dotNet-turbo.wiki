Qoollo BlockingQueue\<T>
===========

BlockingQueue\<T> is a thread-safe queue with limited capacity and blocking. It is similar to standard _BlockingCollection\<T>_ with queue inside, but take advantage of [SemaphoreLight](https://github.com/qoollo/system-class-library/wiki/SemaphoreLight). So the BlockingQueue\<T> works up to 5 times faster, especially in heavy load scenarios. Also BlockingQueue\<T> has several interesting additional methods.


Sample code:
```C#
// Create queue
var queue = new BlockingQueue<int>(boundedCapacity: 100);
int item = 0;

// Enqueue then Dequeue
queue.Enqueue(1);
item = queue.Dequeue();

// Peek methods supported
if (queue.TryPeek(out item))
    Console.WriteLine(item);

// Allow to add element even if bouned capacity reached
queue.EnqueueForced(100);

// You can change capacity in runtime
queue.IncreaseBoundedCapacity(1);
queue.DecreaseBoundedCapacity(1);

// Dispose queue
queue.Dispose();
```


## Performance

All tests performed on CPU with 8 cores. Every iteration has pause for 10 processor ticks (Thread.Spin(10)).

Add thread count / Take thread count | BlockingQueue | BlockingCollection | Boost
-------------------------------------|---------------|--------------------|----------
1 / 1 | 1150 ms | 2020 ms | 43%
4 / 4 | 860 ms | 1900 ms | 54%
16 / 1 | 1290 ms | 16100 ms | 92%
1 / 16 | 1520 ms | 11400 ms | 86%
16 /16 | 910 ms | 2520 ms | 64%