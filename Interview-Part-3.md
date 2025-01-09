## Luxoft

Given infinite stream of integers.
Using only JDK library implement class which would process those integers and at any moment will be able to
provide N unique biggest values among all processed.

Class interface:
1. N is class constructor argument, immutable.
2. void push(int val) - process integers one-by-one.
3. int[] top() or Collection<Integer> top().
 
write unit test to validate it. Make it generic. Make it thread safe. ReadWriteLock in Java, Mutex in Kotlin. 

`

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

`