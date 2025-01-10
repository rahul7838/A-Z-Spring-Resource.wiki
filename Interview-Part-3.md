## Luxoft

Given infinite stream of integers.
Using only JDK library implement class which would process those integers and at any moment will be able to
provide N unique biggest values among all processed.

Class interface:
1. N is class constructor argument, immutable.
2. void push(int val) - process integers one-by-one.
3. int[] top() or Collection<Integer> top().
 
write unit test to validate it. Make it generic. Make it thread safe. ReadWriteLock in Java, Mutex in Kotlin. 

```

class Unique<T: Comparable<T>>(private val numberOfUniqueValues: Int) {

    private val setOfNumber = mutableSetOf<T>()
    private val minHeap = PriorityQueue<T>()

    suspend fun push(number: T) {
        val isAdded = setOfNumber.add(number)
        if (isAdded) {
            minHeap.add(number)
            if (minHeap.size > numberOfUniqueValues) {
                setOfNumber.remove(minHeap.peek())
                minHeap.poll()
            }
        }
    }

    fun top(): List<T> {
        return minHeap.toList()
    }


}

```


Let me analyze the different thread safety options for your Unique<T> class and recommend the best approach:

1. **Using synchronized keyword**:
```kotlin
class Unique<T: Comparable<T>>(private val numberOfUniqueValues: Int) {
    private val setOfNumber = mutableSetOf<T>()
    private val minHeap = PriorityQueue<T>()

    @Synchronized
    fun push(number: T) {
        // ... same implementation
    }

    @Synchronized
    fun top(): List<T> {
        return minHeap.toList()
    }
}
```
Pros:
- Simple to implement
- Guarantees thread safety
Cons:
- Performance impact as it locks the entire object
- Only one thread can execute any method at a time, even top() which is read-only

2. **Using Object-level locking with ReentrantLock**:
```kotlin
class Unique<T: Comparable<T>>(private val numberOfUniqueValues: Int) {
    private val setOfNumber = mutableSetOf<T>()
    private val minHeap = PriorityQueue<T>()
    private val lock = ReentrantLock()

    fun push(number: T) {
        lock.lock()
        try {
            // ... same implementation
        } finally {
            lock.unlock()
        }
    }

    fun top(): List<T> {
        lock.lock()
        try {
            return minHeap.toList()
        } finally {
            lock.unlock()
        }
    }
}
```
Pros:
- More flexible than synchronized
- Supports fairness policy
- Better control over locking timeouts
Cons:
- More complex to implement correctly
- Still locks the entire object

3. **Using Thread-safe collections**:
```kotlin
class Unique<T: Comparable<T>>(private val numberOfUniqueValues: Int) {
    private val setOfNumber = Collections.synchronizedSet(mutableSetOf<T>())
    private val minHeap = PriorityBlockingQueue<T>()

    fun push(number: T) {
        synchronized(this) {  // Still need synchronization for compound operations
            val isAdded = setOfNumber.add(number)
            if (isAdded) {
                minHeap.add(number)
                if (minHeap.size > numberOfUniqueValues) {
                    setOfNumber.remove(minHeap.peek())
                    minHeap.poll()
                }
            }
        }
    }

    fun top(): List<T> {
        synchronized(this) {  // Need synchronization to get consistent snapshot
            return minHeap.toList()
        }
    }
}
```
Pros:
- Individual operations on collections are thread-safe
- Better granularity of locking
Cons:
- Still needs synchronization for compound operations
- Possible performance overhead

4. **Using Atomic Reference with Copy-on-Write collections**:
```kotlin
class Unique<T: Comparable<T>>(private val numberOfUniqueValues: Int) {
    private val state = AtomicReference(State(CopyOnWriteArraySet(), PriorityBlockingQueue()))

    private data class State<T>(
        val setOfNumber: CopyOnWriteArraySet<T>,
        val minHeap: PriorityBlockingQueue<T>
    )

    fun push(number: T) {
        while (true) {
            val currentState = state.get()
            val newState = State(
                currentState.setOfNumber.clone() as CopyOnWriteArraySet<T>,
                PriorityBlockingQueue(currentState.minHeap)
            )
            
            val isAdded = newState.setOfNumber.add(number)
            if (isAdded) {
                newState.minHeap.add(number)
                if (newState.minHeap.size > numberOfUniqueValues) {
                    newState.setOfNumber.remove(newState.minHeap.peek())
                    newState.minHeap.poll()
                }
            }
            
            if (state.compareAndSet(currentState, newState)) {
                break
            }
        }
    }

    fun top(): List<T> {
        return state.get().minHeap.toList()
    }
}
```
Pros:
- Lock-free implementation
- Best scalability for high-contention scenarios
- Consistent snapshots without explicit locking
Cons:
- Most complex to implement
- Memory overhead due to copying

**Recommendation:**
Given your use case, I would recommend using option 3 (Thread-safe collections with synchronized blocks) because:

1. It provides a good balance between simplicity and performance
2. The operations in your class are compound (involving both collections)
3. The synchronization overhead is acceptable since the numberOfUniqueValues is likely small
4. It's easier to maintain and understand compared to the lock-free approach

However, if you have:
- Very high concurrency requirements
- Large numberOfUniqueValues
- Need for absolute maximum throughput

Then consider option 4 (Atomic Reference with Copy-on-Write collections), despite its complexity.

The synchronized keyword (option 1) would be too coarse-grained, and ReentrantLock (option 2) doesn't provide significant advantages over synchronized in this specific case unless you need its additional features like timeouts or fairness policy.

## Thread safety

```
@Test
fun `test to push the data`() {
    CoroutineScope(Dispatchers.Default).launch {
        uniqueTest.push(1)
    }
    CoroutineScope(Dispatchers.Default).launch {
        uniqueTest.push(2)
    }
    CoroutineScope(Dispatchers.Default).launch {
        println(uniqueTest.top())
    }
    CoroutineScope(Dispatchers.Default).launch {
        uniqueTest.push(3)
    }
    CoroutineScope(Dispatchers.Default).launch {
        println(uniqueTest.top())
    }
    CoroutineScope(Dispatchers.Default).launch {
        uniqueTest.push(4)
    }
    CoroutineScope(Dispatchers.Default).launch {
        println(uniqueTest.top())
    }
    val list = uniqueTest.top()
    println(list)
    Assertions.assertEquals(expected, list)
```