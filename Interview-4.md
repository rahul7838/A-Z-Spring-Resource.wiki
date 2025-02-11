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

## Round 2 Milenium

```java
/**
 * Order Matching Engine
 *
 * Implement a simple order matching engine that follows price-time priority and only supports limit orders.
 * You will be given an interface to add orders and print the current order book.
 *
 * The main functionality to implement:
 *
 * - add(side, price, quantity) - Add a limit order to the matching engine. This function returns an ID for the new
 * order being added. If there's a match between a new order and existing orders in the book on the opposite side,
 * a message should be outputted with the quantity and price of the trade.
 *
 * - getBook() - Returns all buy and sell orders as a string, with the orders displayed in the order they will be matched.
 *
 * Guidelines:
 * - Describe the data structures you will use for the solution before implementing it
 * - For this challenge there's no requirements for writing unit tests, simply check the behavior with a few examples
 *   and check the output
 */
public class MatchingEngine {
    Order sellRootOrder = null;
    Order buyRootOrder = null;
    
    public class Order {
        String side;
        double price;
        long quantity;
        Order left;
        Order right;
        
        Order(String side, double price, long quantity) {
            this.side = side;
            this.price = price;
            this.quantity = quantity;
            left = null;
            right = null;
        }
    }
  
    // 50 100 20 100 100 1000 10000 10000 100000
    public int add(String side, double price, long quantity) {
        Order order = new Order(side, price, quantity);
        if(side.equals("buy")) {
            addOrder(buyRootOrder, order);
        } else {
            addOrder(sellRootOrder, order);
        }
        
    }
    
    // buy:
    // 30, 20, 10
    
    // sell:
    //  35, 40, 50  - prices, 
    
    
    
    public boolean addOrder(Order rootOrder, Order order) {
        if(rootOrder == null) {
            rootOrder = order;
        } else {
            double price = rootOrder.price;
            if(price <= order.price) {
                if(rootOrder.right != null) {
                    addOrder(rootOrder.right, order);
                } else {
                    rootOrder.right = order;
                }
            } else {
                if(rootOrder.left != null) {
                    addOrder(rootOrder.left, order);
                } else {
                    rootOrder.left = order;
                }
            }
        }
    }
    
   
    public String getBook() {
        return "";
    }
/*
stock - 50$, 30 unit, buy
---- 30$, 30 unit, sell

*/
    public static void main(String[] args) {
        MatchingEngine engine = new MatchingEngine(); 
 
        // Add buy and sell orders that don't match
        engine.add("buy", 105, 30);  // Order ID: 1
        engine.add("buy", 100, 50);  // Order ID: 2
        engine.add("sell", 130, 20); // Order ID: 3
        engine.add("sell", 120, 40); // Order ID: 4
        System.out.println(engine.getBook());
        
        // Output:
        // Buy Orders:
        // [ID: 1 | Price: 105 | Quantity: 30]
        // [ID: 2 | Price: 100 | Quantity: 50]
        // Sell Orders:
        // [ID: 4 | Price: 120 | Quantity: 40]
        // [ID: 3 | Price: 130 | Quantity: 20]
        
        // Add a matching order
        engine.add("buy", 125, 30); // Order ID: 5
        System.out.println(engine.getBook());

        // Output:        
        // Trade executed: Quantity: 30 | Price: 120
        
        // Buy Orders:
        // [ID: 1 | Price: 105 | Quantity: 30]
        // [ID: 2 | Price: 100 | Quantity: 50]
        // Sell Orders:
        // [ID: 4 | Price: 120 | Quantity: 10]
        // [ID: 3 | Price: 130 | Quantity: 20]
    }
}
```