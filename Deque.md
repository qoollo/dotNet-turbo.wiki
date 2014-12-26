Qoollo Deque
=========

Deque (or double-ended queue) is a generalized queue where elements can be added to or removed from either the front (head) or back (tail).



Sample:
```C#
var deque = new Deque<int>();

// Adding and removing
deque.AddToBack(1);
deque.AddToFront(2);
int val = deque.RemoveFromBack();
int val2 = deque.RemoveFromFront();
```
