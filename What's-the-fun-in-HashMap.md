0. Hashtable and HashMap both uses array and linkedlist as the data structure to store the data.
1. non Thread-safe/unsynchronizded/better performance than HashTable/allows null key
2. default load factor (.75) offers a good tradeoff between time and space costs/higher then lookup cost increase but space overhead decrease
3. initial capacity/a power-of-2 create the internal array/contrary to hashtable which is prime 11
4. If the capacity of array is in power-of-two, the hash code can be easily converted to the index based on a simple AND operation and this seems to be more efficient as compared to modulus operation:

index =  hashCode & (array length-1)

5. collision, each slot of the bucket array is a pointer to a linked list that contains the key-value pairs hashed to the same location.

6. Fail-fast iterators throw ConcurrentModificationException on a best-effort basis
7. to have thread-safe property, use Collections.synchronizedMap

{

Map m = Collections.synchronizedMap(new HashMap());

  Set s = m.keySet();  // Needn't be in synchronized block

  synchronized (m) {  // Synchronizing on m, not s!

      Iterator i = s.iterator(); // Must be in synchronized block

      while (i.hasNext())

          foo(i.next());

  }
 

}
 
8. when the Entries in a linked list reaches 8 (MIN_TREEIFY_CAPACITY;), it converts the linked list to a Balanced Tree