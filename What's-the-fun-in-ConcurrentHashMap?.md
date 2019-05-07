0. a need of frequent Read and less Writes and at the same time without compromising on Thread Safety
1. all operations are thread-safe
2. read is no locking
3. no single locking on the entire data structure in a way that prevents all access
4. fail-safe/Iterators... do not throw ConcurrentModificationException
5. does not allow null to be used as a key or value
6. dynamically expanded when there are too many collisions