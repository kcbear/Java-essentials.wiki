0. a need of frequent Read and less Writes and at the same time without compromising on Thread Safety
1. all operations are thread-safe
2. read is no locking
3. no single locking on the entire data structure in a way that prevents all access
4. fail-safe/Iterators... do not throw ConcurrentModificationException
5. does not allow null to be used as a key or value
6. dynamically expanded when there are too many collisions
7. ConcurrentHashMap creates an array on the top of it and each index of this array represents a HashMap.
8. ConcurrentHashMap: Segment -> HashMap (bucket -> linkedList)
9. instead of single map wide lock, it has multiple Segment level locks.
10. Segment array size = 2 to the power x, where result should be ≥ concurrencyLevel/if u put 10, 16 is assigned
11. size of internal hashmap in a segment? HashEntry[] array size = 2 ^ x ≥ (initialCapacity / concurrencyLevel)/ if (100/8) -> 12 => 16
12. Rehashing is the process of re-calculating the hashcode of already stored entries (Key-Value pairs)

12.1. to move them to another bigger size map when Load factor threshold is reached. 

12.2. when there are too many key collisions [Only after Java 8 as: These TreeBins use a balanced tree to hold nodes (a specialized form of red-black trees), bounding search time to O(log N). ]


https://programmer.help/blogs/exploration-of-concurrenthashmap-principle-for-java-concurrent-programming-notes.html

ConcurrentHashMap will only increase the size of the chain table array in the Segment. This benefit is that the expansion process does not require rehash for the entire ConcurrentHashMap, but only rehash the elements in the Segment once.That's it.
13. https://dzone.com/articles/java-8-concurrenthashmap-atomic-updates