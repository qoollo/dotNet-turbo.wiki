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