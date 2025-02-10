## Milenium hedge fund US

1. We are seeing latency problem when we receive 10k orders. It is reaching 1 sec and we want ultra low latency of 5ms. How can we improve?

Rishabh advice - Think, how you will solve the problem. what could be the normal load latency. what could be the latency when we send only 1 request? Lets 500 ms for normal load. 
Then for peak load achieving 5ms is not possible. Do you think 


2. Mutex in Kotlin. How it uses Condition that we get in java reentrant lock. 
But what about condition what we use with reentrant lock. How can we achieve in kotlin coroutine.

3. why do we use Redis and not java collection for caching.

4. Can we use reentrant lock in kotlin coroutine?

No, you generally shouldn't use ReentrantLock with Kotlin coroutines. The issue is exactly as you understand - ReentrantLock requires unlock to happen in the same thread that called lock, but coroutines can resume on different threads.

5. TreeMap