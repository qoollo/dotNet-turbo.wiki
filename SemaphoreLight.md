Qoollo SemaphoreLight
========

Semaphore is a synchronization primitive that control the access to limited resource.


BCL already have 2 implementations of this primitive: _System.Threading.Semaphore_ and _System.Threading.SemaphoreSlim_. But they are not as fast as possible. _System.Threading.Semaphore_ use the Windows semaphore under cover so it should call WinAPI which gives an overhead. _System.Threading.SemaphoreSlim_ is support async Wait method (which require additional checks) and also badly implemented.


**SemaphoreLight** provide a similar API but outperform standard implementations all the time. This is because it works in lock-free manner when possible.


Sample code:
```C#
var sem = new SemaphoreLight(0);

// Release and wait
sem.Release();
sem.Wait();

// Release and wait with timeout and CancellationToken
sem.Release();
sem.Wait(0, CancellationToken.None);

// you don't need dispose this semaphore, 
// because it does not use any system resource

```