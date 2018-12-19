## Deadlock:

two or more threads are waiting for each other to release the resource they need (lock) and get stuck for infinite time, the situation is called deadlock

## Detect Deadlock:
1. code analysis, nested synchronized block
2. VisualVM on thread dump

## Avoid Deadlock:
1. confine mutable data to a single thread
2. Avoid acquiring more than one lock at a time
3. Shrink synchronized blocks to avoid multiple locking
4. Use an ordering to acquire locks in a fixed sequence
5. safely publish an object reference: 
* you can store it in a static field as part of class initialization; 
* you can store it in a volatile field, a final field, or a field that is accessed with normal locking; 
* you can put it into a concurrent collection

## volatile:

will not be stored in the local cache of a thread. Instead, each thread will access the variable in the main memory. volatile modifier performs no mutual exclusion, it guarantees that any thread that reads the field will see the most recently written value. volatile provides only the communication effects of synchronization

## thread safety:
One is execution control, and the other one is memory visibility. 
* Immutable (String)/Unconditionally thread-safe (Concurrent HashMap)/Conditionally thread-safe (iterators of Collections.synchronized)/Not thread-safe (HashMap)

## long and double  "Nonatomic 64-bit operations."
in Java 64-bit, long and double values were treated as two 32-bit values. a 64-bit write operation is basically performed as two separate 32-bit operation

## liveness(deadlock) and safety failure(wrong result)
* It is not sufficient to synchronize only the write method! Synchronization is not guaranteed to work unless both read and write operations are synchronized. Not only does synchronization prevent threads from observing an object in an inconsistent state, but it ensures that each thread entering a synchronized method or block sees the effects of all previous modifications that were guarded by the same lock
* communication effects OR mutual exclusion (atomicity)?
* inside a synchronized region, **do not invoke a method(alien)** that is designed to be overridden

## CopyOnWriteArrayList
* perfect for observer lists, which are rarely modified and often traversed
* iterator with snapshot of internal data/**remove**() is unSupportedOperationException

## various techniques to achieve high concurrency
* lock splitting
* lock striping
* nonblocking concurrency control

## **Executors.newCachedThreadPool** is **not** a good choice for a heavily loaded production **server**

If no threads are available, a new one is created. If a server is so heavily loaded that all of its CPUs are fully utilized and more tasks arrive, more threads will be created

## Synchronizers 
* objects that enable threads to wait for one another, allowing them to coordinate their activities.
* **CountDownLatch/ /Semaphore**/CyclicBarrier/Exchanger/Phaser
* thread starvation deadlock

## wait and notify
* must be invoked inside a synchronized region that locks the object on which it is invoked
* Always use the wait loop idiom to invoke the wait method; never invoke it outside of a loop



***

from Programming in Scala (Martin Odersky)

**Java’s threading model is built around shared memory and locking**,
a model that is often difficult to reason about, especially as systems scale up
in size and complexity. It is hard to be sure you don’t have a race condition
or deadlock lurking—something that didn’t show up during testing, but
might just show up in production. 

**Scala** also offers an additional library that essentially implements **Erlang’s actor model**.
**Actors are concurrency abstractions** that can be implemented on top of
threads. **They communicate by sending messages** to each other. An actor can
perform two basic operations, message send and receive