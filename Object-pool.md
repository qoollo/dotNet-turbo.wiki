Qoollo Object Pool
=========

Object Pool is a container of already initialized objects kept ready to use.
A client of the pool will request an object from the pool and perform operations on the returned object. When the client has finished, it returns the object to the pool rather than destroying it.


The library contains 4 different types of object pools:

1. Static object pool - a simple and fast container of elements, that manually added by user;
2. Dynamic object pool - object pool, that can dynamically create and destroy elements according to current workload;
3. Balancing static object pool - static object pool, where every element has priority, so the pool returns the best of currently available;
4. Balancing dynamic object pool - dynamic object pool, where every element has priority, so the pool returns the best of currently available;


All implementations are thread safe and highly optimized for concurrent access.


## Static object pool

Static object pool is implemented by class 'StaticPoolManager'. Here the sample of usage:
```C#
// Creating the pool
var pool = new StaticPoolManager<SqlConnection>("name");

// fill the pool
for (int i = 0; i < 10; i++)
{
    var con = new SqlConnection("connection string");
    con.Open();
    pool.AddElement(con);
}

// using the pool
using (var element = pool.Rent())
{
    var cmd = element.Element.CreateCommand();
    cmd.ExecuteNonQuery();
}

// remove invalid elements from pool
using (var element = pool.Rent())
{
    element.Element.Dispose();
    pool.RemoveElement(element);
}

// Dispose the pool (by default it call dispose on every element inside)
pool.Dispose();
```
