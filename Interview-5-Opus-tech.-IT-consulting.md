1. Coding question.
 Two SUM. Given target and array integer. Find the number of pair equal to target.

Input:
int[] numbers = {10, 15,20,25,-5,0,30, 5};
int target = 10;
Output: 2

2. What are the transactions we need to define for Transaction management. 
 
@Transactional and @EnableTransactionManagement

3. Attributes of Transactional. What are different Isolation level. what are different propagation level.

4. What are the ways to create create Thread Pool. 6 ways. Single, cached, fixed, scheduled, fork and 1 more

5. How Thread pool work internally?

6. Why wait, notify and notifyAll belong to object and not thread.

7. What is the structure changes done in HashMap in Java 8.

8. Overriding i.e. polymorphism. 

```
class Parent {

public void getName() {

}

}

class Child extends Parent {

public void getName() throws Exception {

}


}


```

will it work or give compile time exception.

9. What are the ways to query database when using JPA. @NamedQuery, @Query, using method findId


## Synechron 

1. How Autoconfiguration work internally in spring boot
2. What is dependency injection and inversion of control
3. What are different cache eviction policy and explain them
4. what are the tools we use to find the bottleneck in spring application.
5. what are the ways to optimise database query. Database projection?
6. What is identity hashmap
7. what happen when hash collision happen in HashMap. How do we retrieve elements? It create linkedlist. 
8. why String is immutable?
9. why we have immutable objects?
10. How java manages memory. Do you know about young generation, old generation?
11. what is the algorithm used by GC
6. Core JAVA

```java
serialisable class contains this field. Will it work?
static int x;
final int y;
static final int z;
volatile int v;
----------------------------------------
interface i1
-> default void test();

interface i2
-> default void test();

class A implements i1, i2

--------------------------------------------

try
{ int a=5/0;
return 1;
}
catch(Arthi... e)
{
return 2;
}
finally{ return 3;}
```
7. Problem statement

```java
//i/p={-17,51-1,21,41,8,9,10,1}
        //o/p={-17,-1,1,10}
        findNumberStartingWithOne(Arrays.asList(-17,51,-1,21,41,8,9,10,1));

 public static void findNumberStartingWithOne(List<Integer> arr) {
        boolean isNegative = false;
        for(int i = 0; i < arr.size(); i++) {
            Integer t = arr.get(i);
            if(t < 0) {
                isNegative = true;
            } else {
                isNegative = false;
            }
            String s = t.toString();
            char first;
            if(isNegative) {
                first = s.charAt(1);
            } else {
                first = s.charAt(0);
            }

            if(first == '1') {
                System.out.println(t);
            }
        }
    }

```

## Milenium Hedge fund 

```Java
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