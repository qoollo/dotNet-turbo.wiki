Qoollo Read Only Collections
=========


Library provides several read-only wrappers for most commonly used collections:
```C#
List<int> testList = new List<int>();
ReadOnlyList<int> readOnlyList = testList.AsReadOnlyList();

Dictionary<int, int> testDictionary = new Dictionary<int, int>();
ReadOnlyDictionary<int, int> readOnlyDictionary = testDictionary.AsReadOnlyDictionary();

HashSet<int> testHashSet = new HashSet<int>();
ReadOnlyHashSet<int> readOnlyHashSet = testHashSet.AsReadOnlyHashSet();
```