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


## Let me analyze the different thread safety options for your Unique<T> class and recommend the best approach:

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

Ah, I see the issue. Making methods thread-safe with `@Synchronized` doesn't guarantee the order of execution or the final state when dealing with concurrent operations. Let me explain:

1. **The Problem**:
- Your test launches multiple coroutines that run concurrently
- Even though each individual `push()` and `top()` operation is thread-safe, the order in which they execute is non-deterministic
- The test also mixes concurrent (coroutines) and sequential operations
- The test doesn't wait for coroutines to complete before checking the final result

2. **Here's a corrected version of your test**:
```kotlin
@Test
fun `test to push the data`() = runBlocking {
    // Create a list of jobs to track all coroutine operations
    val jobs = mutableListOf<Job>()
    
    // Launch coroutines and store their jobs
    jobs += launch(Dispatchers.Default) { uniqueTest.push(1) }
    jobs += launch(Dispatchers.Default) { uniqueTest.push(2) }
    jobs += launch(Dispatchers.Default) { 
        println("First top: ${uniqueTest.top()}")
    }
    jobs += launch(Dispatchers.Default) { uniqueTest.push(3) }
    jobs += launch(Dispatchers.Default) { 
        println("Second top: ${uniqueTest.top()}")
    }
    jobs += launch(Dispatchers.Default) { uniqueTest.push(4) }
    jobs += launch(Dispatchers.Default) { 
        println("Third top: ${uniqueTest.top()}")
    }

    // Wait for all coroutines to complete
    jobs.forEach { it.join() }

    // Now do the sequential operations
    val expected = listOf(1, 2, 3, 4, 5, 6)
    uniqueTest.push(1)
    uniqueTest.push(2)
    uniqueTest.push(3)
    uniqueTest.push(4)
    uniqueTest.push(5)
    uniqueTest.push(6)
    
    val list = uniqueTest.top()
    println("Final list: $list")
    assertEquals(expected, list)
}
```

3. **If you want to test specific ordering**, you need to chain the operations:
```kotlin
@Test
fun `test ordered operations`() = runBlocking {
    val result = mutableListOf<List<Int>>()
    
    // Chain operations to ensure specific order
    launch(Dispatchers.Default) {
        uniqueTest.push(1)
        result.add(uniqueTest.top())
        
        uniqueTest.push(2)
        result.add(uniqueTest.top())
        
        uniqueTest.push(3)
        result.add(uniqueTest.top())
    }.join() // Wait for completion

    // Now you can make assertions about the intermediate states
    assertEquals(listOf(1), result[0])
    assertEquals(listOf(1, 2), result[1])
    assertEquals(listOf(1, 2, 3), result[2])
}
```

4. **Important Points about Thread Safety**:
- Thread safety ensures that individual operations won't corrupt the data structure
- It doesn't guarantee:
  - The order of operations between threads
  - The timing of operations
  - The intermediate states when multiple threads are operating
- If you need specific ordering or states, you need to:
  - Either chain the operations explicitly
  - Or use synchronization mechanisms like CountDownLatch or barriers
  - Or wait for all operations to complete before making assertions

5. **If you need deterministic testing**, consider:
```kotlin
@Test
fun `test deterministic behavior`() = runBlocking {
    val barrier = CyclicBarrier(3) // For 3 operations
    
    launch(Dispatchers.Default) {
        barrier.await()
        uniqueTest.push(1)
    }
    
    launch(Dispatchers.Default) {
        barrier.await()
        uniqueTest.push(2)
    }
    
    launch(Dispatchers.Default) {
        barrier.await()
        uniqueTest.push(3)
    }
    
    delay(100) // Give time for operations to complete
    
    val result = uniqueTest.top()
    assertTrue(result.containsAll(listOf(1, 2, 3)))
}
```

Remember: Thread safety is about preventing data corruption and race conditions, not about guaranteeing execution order. If you need specific ordering or states in your tests, you need to explicitly control the execution flow using coroutine mechanisms or synchronization primitives.

## Lock give more flexibility and functionality

Let me explain these three points about Lock mechanisms in concurrent programming in simpler terms:

1. `trylock()` - Non-blocking Lock Testing:
   - Think of it like trying to open a bathroom door - you try the handle once
   - If it's unlocked (available), you get in (acquire the lock) and the method returns true
   - If it's locked (someone else has it), you immediately know you can't enter (returns false)
   - You don't wait around - you immediately know if you got it or not
   - Example:
   ```java
   Lock door = new Lock();
   if (door.trylock()) {
       // Got the lock, do something
   } else {
       // Couldn't get lock, do something else
   }
   ```

2. `trylock(timeout)` - Lock with Timeout:
   - Like waiting in line for a bathroom, but with a time limit
   - You'll wait up to the specified time to get the lock
   - If you get the lock within your timeout period, great!
   - If time runs out before you get the lock, you give up and do something else
   - Example:
   ```java
   Lock door = new Lock();
   if (door.trylock(5000)) { // Wait up to 5 seconds
       // Got the lock within 5 seconds
   } else {
       // Couldn't get lock within 5 seconds
   }
   ```

3. Interruptible Lock:
   - Like waiting for the bathroom, but someone can tap your shoulder to tell you to do something else
   - While a thread is waiting to acquire the lock, it can be interrupted
   - This is useful when you need to cancel a waiting thread
   - Example:
   ```java
   Lock door = new Lock();
   try {
       door.lockInterruptibly();
       // Got the lock
   } catch (InterruptedException e) {
       // Someone interrupted us while waiting
   }
   ```

Real-world analogy:
Imagine you're at a busy restaurant:
1. `trylock()` is like checking if a table is free - you look once and immediately know
2. `trylock(timeout)` is like waiting 30 minutes for a table, but leaving if you don't get one in that time
3. Interruptible lock is like waiting for a table, but your friend can call you away at any time

These mechanisms give you different ways to handle resource contention in concurrent programming, allowing your program to be more flexible and responsive rather than just getting stuck waiting indefinitely.

## Let me explain reentrant locks and reentrancy:

A reentrant lock (also called recursive lock) is a synchronization mechanism that:

1. Allows the same thread to acquire the same lock multiple times without deadlocking
2. Keeps track of how many times the lock was acquired
3. Requires the same number of unlocks as locks to fully release

Here's a practical example:

```java
class ReentrantExample {
    private ReentrantLock lock = new ReentrantLock();
    
    public void outer() {
        lock.lock();  // First acquire
        try {
            // Do something
            inner();  // Same thread can acquire lock again
        } finally {
            lock.unlock();
        }
    }
    
    public void inner() {
        lock.lock();  // Second acquire by same thread
        try {
            // Do something else
        } finally {
            lock.unlock();
        }
    }
}
```

Reentrancy in this context means that:
- The same thread can "reenter" critical sections protected by the same lock
- Each lock acquisition increases an internal counter
- Each unlock decreases the counter
- The lock is only fully released when the counter reaches zero

Without reentrancy, the above code would deadlock because inner() would try to acquire a lock that's already held by the same thread.

This is particularly useful when you have recursive methods or nested method calls that need to access shared resources protected by the same lock. The "finally" block is crucial because it ensures the lock gets released even if an exception occurs, preventing deadlocks.

A real-world analogy would be like having a special key that:
1. You can use multiple times to go deeper into a secure building
2. Keeps track of how deep you've gone
3. Requires you to "unlock" the same number of times to fully exit the building

## Fair Mode

Let me break down this paragraph about fair mode in ReentrantLock:

1. Fair Mode vs Unfair Mode:
```java
// Fair mode enabled
ReentrantLock fairLock = new ReentrantLock(true);

// Unfair mode (default)
ReentrantLock unfairLock = new ReentrantLock(false);
```

2. How they work:
- Fair Mode:
  - Works like a proper queue - first come, first served
  - If Thread A has been waiting longer than Thread B, Thread A gets the lock first
  - Prevents starvation (no thread waits indefinitely)
  - More predictable wait times between threads

- Unfair Mode (Default):
  - No guaranteed order
  - Any thread can get the lock when it becomes available
  - Some threads might get lucky and acquire the lock multiple times while others wait
  - Can lead to starvation of some threads

3. Performance Trade-off:
```java
ReentrantLock fairLock = new ReentrantLock(true);

// This will be slower in high-contention scenarios
void fairMethod() {
    fairLock.lock();
    try {
        // Critical section
    } finally {
        fairLock.unlock();
    }
}
```

Fair mode has lower throughput because:
- It must maintain and check the waiting queue
- Can't optimize by letting a recently active thread immediately reacquire the lock
- Requires more context switching between threads

4. Special Case - tryLock():
```java
ReentrantLock fairLock = new ReentrantLock(true);

// This ignores fairness!
if (fairLock.tryLock()) {
    try {
        // Critical section
    } finally {
        fairLock.unlock();
    }
}
```

The `tryLock()` method is special:
- It ignores the fairness setting
- Will grab the lock if it's free, even if other threads are waiting
- This behavior only applies to tryLock() without a timeout parameter
- With a timeout parameter, fairness is respected

Think of it like this:
- Fair mode is like a proper queue at a bank - first come, first served
- Unfair mode is like a crowd around a counter - whoever pushes through gets served
- tryLock() is like checking if the counter is free and jumping in, regardless of the queue

## What are benefit of Reentrant Lock vs Synchronised keyword

Let me compare reentrancy and synchronized blocks to explain their key benefits and tradeoffs:

Reentrancy (using ReentrantLock) offers several advantages over synchronized blocks:

1. Lock Flexibility
- Reentrancy allows you to acquire and release locks in different methods/scopes
- Synchronized blocks must be released in the same block they were acquired
- This flexibility enables more complex locking patterns like:
```java
Lock lock = new ReentrantLock();

void methodA() {
    lock.lock();
    try {
        // Do something
        methodB(); // Can acquire same lock again
    } finally {
        lock.unlock();
    }
}
```

2. Interruptible Locking
- ReentrantLock allows thread interruption while waiting for locks
- Synchronized blocks cannot be interrupted when waiting
```java
Lock lock = new ReentrantLock();
try {
    // Can be interrupted while waiting
    lock.lockInterruptibly(); 
    // Critical section
} catch(InterruptedException e) {
    // Handle interruption
} finally {
    lock.unlock();
}
```

3. Timeout Support
- ReentrantLock lets you specify timeouts for lock acquisition
- Synchronized blocks will wait indefinitely
```java
if(lock.tryLock(1, TimeUnit.SECONDS)) {
    try {
        // Got the lock within 1 second
    } finally {
        lock.unlock();
    }
} else {
    // Failed to get lock within timeout
}
```

4. Lock Fairness
- ReentrantLock can be configured for fair ordering
- Synchronized blocks don't guarantee fairness
```java
// Creates fair lock where longest-waiting thread gets priority
Lock fairLock = new ReentrantLock(true);
```

However, synchronized blocks have some advantages too:

1. Simpler Syntax
- Less verbose and easier to understand
- Automatic lock release even with exceptions
```java
synchronized(this) {
    // Critical section
} // Lock automatically released
```

2. Built-in Language Support
- No additional classes needed
- JVM can potentially optimize better

The choice between them depends on your needs:
- Use synchronized for simple locking scenarios
- Use ReentrantLock when you need the additional features like timeouts, interruption, or fairness
- ReentrantLock is better for complex locking patterns or when you need more control

## Let me break down this explanation of ReentrantReadWriteLock:

1. Basic Concept:
- It's a type of lock in concurrent programming that allows threads to acquire the lock multiple times (reentrant behavior)
- It has two separate internal locks: one for reading and one for writing
- Multiple threads can read simultaneously, but only one thread can write at a time

2. Key Advantage:
- Better concurrency compared to mutual exclusion locks (like synchronized blocks or ReentrantLock)
- Allows multiple readers to access the protected resource at the same time

3. Performance Factors to Consider:

Hardware Impact:
- Requires multiprocessor/multi-core systems to fully leverage the concurrent read capabilities

Access Pattern Dependencies:
- Read/Write Ratio: Works best when reads are frequent and writes are rare
- If writes happen often, it behaves similar to a regular mutex lock, reducing its benefits

Concurrency Factors:
- Thread Contention: The number of threads competing for access affects performance
- Operation Duration: For very quick read operations, the overhead of managing the read-write lock might outweigh its benefits compared to simpler locks

4. Practical Advice:
The text emphasizes that you need to analyze your specific use case to determine if ReentrantReadWriteLock is appropriate. Consider:
- Your application's read/write patterns
- The duration of operations
- The number of concurrent threads
- The actual performance impact in your specific scenario

For example, this lock would be ideal for a cache that is frequently read but rarely updated, running on a multi-core system with many threads. However, it might not be suitable for a data structure that has frequent writes or very quick read operations.

## Cache access with multiple reader and writer.

Let me explain this code which demonstrates a classic reader-writer scenario using a cache implementation.

The program demonstrates concurrent access to a cache (implemented as a HashMap) where:
1. Multiple readers can read simultaneously
2. Only one writer can write at a time
3. When a writer is writing, no reader can read
4. When readers are reading, no writer can write

Here's the breakdown of key components:

1. The Cache Setup:
```java
HashMap<String, Object> cache = new HashMap<>();
ReentrantReadWriteLock lock = new ReentrantReadWriteLock();
cache.put("key", -1); // Initial value
```
- A HashMap is used as a simple cache with a single key-value pair
- A ReentrantReadWriteLock provides the read-write locking mechanism

2. Thread Pool:
```java
ExecutorService es = Executors.newFixedThreadPool(15);
```
- Creates a thread pool with 15 threads
- Used to execute 1 writer and 4 reader tasks

3. The Writer Thread:
```java
static void writerThread(HashMap<String, Object> cache, ReadWriteLock lock) {
    for (int i = 0; i < 9; i++) {
        Thread.sleep(random.nextInt(50));  // Random delay
        lock.writeLock().lock();
        try {
            System.out.println("Acquired write lock");
            cache.put("key", random.nextInt(1000));
        } finally {
            lock.writeLock().unlock();
        }
    }
}
```
- Attempts to write 9 times with random delays
- Acquires a write lock before updating the cache
- Writes a random value between 0-999
- Always releases the lock using finally block

4. The Reader Thread:
```java
static void readerThread(HashMap<String, Object> cache, ReadWriteLock lock) {
    for (int i = 0; i < 3; i++) {
        Thread.sleep(random.nextInt(100));  // Random delay
        lock.readLock().lock();
        try {
            System.out.println("Acquire read lock and reading key = " + cache.get("key"));
        } finally {
            lock.readLock().unlock();
        }
    }
}
```
- Each reader reads 3 times with random delays
- Acquires a read lock before reading
- Multiple readers can hold read locks simultaneously
- Always releases the lock using finally block

The key synchronization properties provided by ReentrantReadWriteLock are:
- Multiple readers can read simultaneously (shared lock)
- Only one writer can write at a time (exclusive lock)
- When a writer holds the lock, no readers can acquire it
- When one or more readers hold the lock, no writer can acquire it

This implementation demonstrates a common pattern in caching systems where:
- Reading stale data is acceptable
- Writer updates periodically
- Data consistency during writes is maintained
- Multiple readers can access data concurrently for better performance

The random delays simulate real-world scenarios where reads and writes happen at unpredictable intervals, making this a realistic example of cache synchronization.

## CompletableFuture 

I'll explain CompletableFuture in detail with practical examples.

CompletableFuture is an enhanced Future that supports composable asynchronous programming. Here's a comprehensive breakdown:

1. Basic Creation:
```java
// Create CompletableFuture
CompletableFuture<String> future = new CompletableFuture<>();

// Static factory methods
CompletableFuture<String> future1 = CompletableFuture.supplyAsync(() -> "Result");
CompletableFuture<Void> future2 = CompletableFuture.runAsync(() -> System.out.println("Task"));
```

2. Transformation and Chaining:
```java
CompletableFuture<String> future = CompletableFuture.supplyAsync(() -> "Hello")
    .thenApply(s -> s + " World")      // Transform result
    .thenApplyAsync(s -> s.toUpperCase()); // Transform asynchronously

// Chain with no return value
future.thenAccept(result -> System.out.println(result));
future.thenRun(() -> System.out.println("Completed"));
```

3. Error Handling:
```java
CompletableFuture<String> future = CompletableFuture.supplyAsync(() -> {
    if (Math.random() < 0.5) throw new RuntimeException("Error!");
    return "Success";
})
.exceptionally(throwable -> {
    System.err.println("Error occurred: " + throwable.getMessage());
    return "Default Value";
})
.handle((result, throwable) -> {
    if (throwable != null) {
        return "Handled Error: " + throwable.getMessage();
    }
    return "Success: " + result;
});
```

4. Combining Multiple Futures:
```java
CompletableFuture<String> future1 = CompletableFuture.supplyAsync(() -> "Hello");
CompletableFuture<String> future2 = CompletableFuture.supplyAsync(() -> "World");

// Combine two futures
CompletableFuture<String> combined = future1
    .thenCombine(future2, (s1, s2) -> s1 + " " + s2);

// Wait for both to complete
CompletableFuture<Void> allOf = CompletableFuture.allOf(future1, future2);

// Get first completed
CompletableFuture<Object> anyOf = CompletableFuture.anyOf(future1, future2);
```

5. Advanced Composition:
```java
public class OrderService {
    public CompletableFuture<Order> processOrder(String orderId) {
        return CompletableFuture.supplyAsync(() -> findOrder(orderId))
            .thenCompose(order -> 
                CompletableFuture.supplyAsync(() -> enrichOrderDetails(order))
            )
            .thenApplyAsync(this::calculateTotalPrice)
            .thenApplyAsync(this::applyDiscounts)
            .exceptionally(throwable -> {
                logError("Order processing failed", throwable);
                return createEmptyOrder(orderId);
            })
            .thenApply(order -> {
                markOrderProcessed(order);
                return order;
            });
    }

    // Parallel processing example
    public CompletableFuture<OrderResult> processOrderParallel(String orderId) {
        CompletableFuture<UserDetails> userDetailsFuture = 
            CompletableFuture.supplyAsync(() -> fetchUserDetails(orderId));
            
        CompletableFuture<InventoryStatus> inventoryFuture = 
            CompletableFuture.supplyAsync(() -> checkInventory(orderId));
            
        CompletableFuture<PaymentStatus> paymentFuture = 
            CompletableFuture.supplyAsync(() -> processPayment(orderId));

        return CompletableFuture.allOf(
            userDetailsFuture, 
            inventoryFuture, 
            paymentFuture
        ).thenApply(v -> createOrderResult(
            userDetailsFuture.join(),
            inventoryFuture.join(),
            paymentFuture.join()
        ));
    }
}
```

6. Timeout Handling:
```java
CompletableFuture<String> future = CompletableFuture.supplyAsync(() -> {
    // Simulate long running task
    Thread.sleep(2000);
    return "Result";
})
.orTimeout(1, TimeUnit.SECONDS)
.exceptionally(throwable -> {
    if (throwable instanceof TimeoutException) {
        return "Timeout occurred";
    }
    return "Other error: " + throwable.getMessage();
});
```

7. Custom Executor:
```java
ExecutorService executor = Executors.newFixedThreadPool(10);

CompletableFuture<String> future = CompletableFuture.supplyAsync(() -> {
    // Task logic
    return "Result";
}, executor);
```

8. Real-world Example - Async REST API calls:
```java
public class UserService {
    private final RestTemplate restTemplate;
    private final ExecutorService executor;

    public CompletableFuture<UserProfile> getUserProfile(String userId) {
        return CompletableFuture.supplyAsync(() -> {
            // Get basic user info
            return restTemplate.getForObject("/users/" + userId, User.class);
        }, executor)
        .thenCompose(user -> {
            // Get user preferences in parallel with orders
            CompletableFuture<UserPreferences> preferencesFuture = 
                CompletableFuture.supplyAsync(() -> 
                    restTemplate.getForObject("/users/" + userId + "/preferences", 
                    UserPreferences.class));
                    
            CompletableFuture<List<Order>> ordersFuture = 
                CompletableFuture.supplyAsync(() -> 
                    restTemplate.getForObject("/users/" + userId + "/orders", 
                    new ParameterizedTypeReference<List<Order>>() {}));

            // Combine results
            return preferencesFuture.thenCombine(ordersFuture, 
                (preferences, orders) -> new UserProfile(user, preferences, orders));
        })
        .orTimeout(5, TimeUnit.SECONDS)
        .exceptionally(throwable -> {
            log.error("Error fetching user profile", throwable);
            return UserProfile.getDefaultProfile(userId);
        });
    }
}
```

Key Points to Remember:
- Use thenApply() when your transformation returns a value
- Use thenAccept() when you don't need to return a value
- Use thenCompose() for chaining futures (flatMap)
- Use thenCombine() when you need results from two independent futures
- Handle exceptions using exceptionally() or handle()
- Use async variants (thenApplyAsync etc.) when you want to execute on a different thread
- Be careful with join() or get() - they block the current thread
- Always provide timeout mechanisms for production code
- Consider using custom executors for better resource management

# Callable and Runnable 

I'll explain multithreading in Java with a focus on ExecutorService, covering both scenarios where we need task results and "fire-and-forget" operations.

Let's break this down into key concepts:

1. ExecutorService Basics:
```java
// Creating ExecutorService instances
ExecutorService singleThreadExecutor = Executors.newSingleThreadExecutor();
ExecutorService fixedThreadPool = Executors.newFixedThreadPool(4);
ExecutorService cachedThreadPool = Executors.newCachedThreadPool();
```

2. When You Need Results (Using Future):
```java
// Task that returns a result
Callable<String> callableTask = () -> {
    Thread.sleep(1000);
    return "Task completed";
};

// Submit task and get Future
Future<String> future = executorService.submit(callableTask);

// Get result (blocks until completion)
try {
    String result = future.get();
    // Get with timeout
    String resultWithTimeout = future.get(2, TimeUnit.SECONDS);
} catch (InterruptedException | ExecutionException | TimeoutException e) {
    // Handle exceptions
}
```

3. Fire-and-Forget Tasks (Using Runnable):
```java
// Task with no return value
Runnable runnableTask = () -> {
    try {
        Thread.sleep(1000);
        System.out.println("Background task executed");
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
    }
};

// Execute without tracking
executorService.execute(runnableTask);
```

4. Multiple Tasks Management:
```java
// Submit multiple tasks
List<Callable<String>> tasks = Arrays.asList(
    () -> "Task 1",
    () -> "Task 2",
    () -> "Task 3"
);

// Execute all tasks
List<Future<String>> futures = executorService.invokeAll(tasks);

// Execute tasks and get first result
String firstResult = executorService.invokeAny(tasks);
```

5. Proper Shutdown:
```java
// Initiate shutdown - no new tasks accepted
executorService.shutdown();

// Wait for completion with timeout
boolean completed = executorService.awaitTermination(1, TimeUnit.MINUTES);

// Force shutdown
List<Runnable> unfinishedTasks = executorService.shutdownNow();
```

6. Practical Example Combining Both Approaches:
```java
public class TaskManager {
    private final ExecutorService executorService;
    
    public TaskManager(int threadPoolSize) {
        this.executorService = Executors.newFixedThreadPool(threadPoolSize);
    }
    
    // Fire-and-forget task
    public void processBackgroundTask(String data) {
        executorService.execute(() -> {
            try {
                // Process data
                saveToDatabase(data);
                sendNotification("Data processed: " + data);
            } catch (Exception e) {
                logError("Background processing failed", e);
            }
        });
    }
    
    // Task with result
    public Future<ProcessingResult> processDataWithResult(String data) {
        return executorService.submit(() -> {
            // Process data
            ProcessingResult result = processData(data);
            // Additional processing
            enrichResult(result);
            return result;
        });
    }
    
    // Scheduled task with CompletableFuture
    public CompletableFuture<ProcessingResult> processAsync(String data) {
        return CompletableFuture.supplyAsync(() -> {
            return processData(data);
        }, executorService);
    }
}
```

Key Best Practices:

1. Exception Handling:
- Always handle exceptions in tasks to prevent silent failures
- Use UncaughtExceptionHandler for unhandled exceptions
- Consider using CompletableFuture for better exception handling

2. Thread Pool Sizing:
- Fixed thread pools: Use number of cores + 1 for CPU-intensive tasks
- For I/O-bound tasks: Higher thread counts may be appropriate
- Monitor and adjust based on performance metrics

3. Task Granularity:
- Keep tasks relatively small and focused
- Avoid blocking operations in fire-and-forget tasks
- Consider using CompletableFuture for complex task chains

4. Resource Management:
- Always properly shutdown ExecutorService
- Use try-with-resources when appropriate
- Monitor thread pool metrics in production

Remember:
- Use Future when you need results
- Use execute() for fire-and-forget tasks
- Consider CompletableFuture for complex async operations
- Always implement proper shutdown mechanisms
- Handle exceptions appropriately in both types of tasks

