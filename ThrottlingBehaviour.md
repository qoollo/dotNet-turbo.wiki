Qoollo ThrottlingBehaviour 
============


ThrottlingBehaviour is a primitive responsible for regulating the rate at which application processing is conducted.


**ThrottleBehavior** sample:
```C#
ThrottleBehavior throttler = new ThrottleBehavior(maxRequestPerSecond: 100);

if (throttler.AddHit())
{
    //do work
    Console.WriteLine("hit ok");
}
```



**CPUThrottleBehavior** - ThrottleBehavior that call Sleep when execution quota is exceeded.


CPUThrottleBehavior sample:
```C#
CPUThrottleBehavior cpuThrottler = new CPUThrottleBehavior(maxRequestPerSecond: 100);

while (true)
{
    if (cpuThrottler.AddHit())
    {
        Console.WriteLine("hit registered");
    }
}
```
