# 2nd round Brevan Howard (Tech-1)
(Already had 1 Cultural and tech fit round.)
1. What is difference between monolithic and micro-services architecture.
2. Kotlin questions, coroutine, sealed class, extension function
3. Write SQL query. Given an employee table find all rows with same salary.
4. how u implement CSRF.
5. Message broker?
6. How u manage encryption?
6. How would u implement security?
7. Problem statement 
```
given an array of number keep all the duplicate number first and then keep unique number
2 3 4 2 4 5 3 6 1
2 2 3 3 4 4 5 6 1
```
8. Difference between abstract factory and factory design pattern.
9. Name design pattern.
10. How would u implement authentication and authorisation.
11. SQL characteristics
12. how would u improve the performance of Query 
13. What is difference between abstract class and interface
14. Tell about the OOPs concept
15. HashTable vs ConcurrenthashMap?
16. Collection vs Collections.
17. Give real example of Liskosiv principle and interface segregation.
18. what are different types of indexation
19. What is lock and unlock in Kotlin
20. 

# HILTI 1st Round Tech

1. Kotlin Coroutine.
2. Mockito, ArguementCapture.
3. Coding 
```
# array of n elements -> [a, b, c.... n]
# Maximum sum of n-1 elements
# Minimum sum of n-1 elements


# 1 2 -1 -3 4 maxSum = 6, minSum = -1

#

public Integer maxSum(List<Integer> list) {

  Integer minValue = list.get(0);
  Integer totalSum = 0;
  Integer s = list.size();
  
  for(int i = 0; i<s; i++) {
      Integer temp = list.get(i);
      total = total + temp;
       if(minValue > temp) {
           minValue = temp;
       }
  }
   totalSum = totalSum - minValue;
  
  return totalSum;
}
```
4. Do u manage CI/CD or its different Ops team.
5. U scrum frame-work? Do u follow all ceremonies. Spring planning, PI planning, Spring refinement, demo, spring retrospective.
6. Do u use sonar cube? 

# HILTI Round 2
1. Given problem statement. Given the list of heights of houses. Find the number of house receiving sun light. 
```
heights [8,2,3,4,5,8,9,20]
house-8,9,20 will receive sun lights.
```

# Qatar Airways
1. How would u do performance testing on APIs. Stress testing. What are the ways to do performance testing in spring boot.
2. What is the process involved in production release.
3. how would u find memory leak in spring boot.
4. Tell me some design principle of Micro-service
5. What is memory improvement from java 8 compared to java 7.
6. If we have bot attack on our apis. How we will stop.
7. Which tool to use to automate the testing of api integration in CI/CD.
8. How will do input validation for your api request. (Method level security)
9. What is Runner in unit testing
10. JVM architecture component.
11. In one database per micro-service architecture. Do we have one schema or per schema per database.

# GSPANN (Williom Sonama) 

1. Hibernate related question (Cascading, )
2. Spring AOP related question
3. Kafka (Topic, partition, Messages, offset)
4. Saga Pattern, Micro-service design pattern
5. Deisgn pattern (State pattern, Strategy pattern, Proxy pattern)
6. When we have db per micro-service. How 2 micro service communicate.
7. ThreeSum, TwoSum, Balanced brackets
8. Which logging 3rd party framework u use?
9. What is servlet? Is servlet part of spring framework?
10. Given a scenario. where we have 1 service to show product another service to add product to cart. then another service to checkout. and the payment service. How does this service communicate each other?
11. How would u implement rate limit to your application
12. How to Prevent DDOS attack. Which spring framework can be used?
13. LinkedHashMap, Blocking Queue?
14. How to create multiple instance in Spring boot when creating Bean?
15. How to manage scope and lifecycle of beans.
16. How to handle different profile in spring boot (environment, like dev, test etc)
17. Suppose we have 2 main application class with @sprinbootApplication. some time we want to execute main1 and some time main2. How to do tha t which annotation is used?
18. Have u used Resillance4j or Bucket4j?
19. CAP theorem 
20. How would you unit test the Exception part of your code. (assertThrows)
21. What is powerMockito, mockito.
22. Spring security. How to do authentication of the user?
23. What is difference between dos and DDOS?
24. Is it possible to update from post? If yes, them why do we have put. If we can do the things from post?
25. How parallel stream work internally.

## SQL interview Question

I'll act as an interviewer and ask you SQL questions based on real-life scenarios. Let's begin!

**Interviewer**: Hello! Thank you for joining us today. I'll be asking you some SQL questions based on practical scenarios. Are you ready to begin?

Here's your first question:

Scenario 1:
Imagine you're working for an e-commerce company. We have two tables:
- `orders` (order_id, customer_id, order_date, total_amount)
- `customers` (customer_id, customer_name, email, join_date)

Question: The marketing team wants to identify loyal customers who have made purchases of more than $1000 in total during the last 3 months. They need their names and email addresses to send them special promotional offers. Can you write a query for this?

Please provide your solution, and then we can move on to the next scenario.

SELECT 
    c.customer_name,
    c.email,
    SUM(o.total_amount) as total_spent
FROM orders o
JOIN customers c 
    ON o.customer_id = c.customer_id
WHERE o.order_date >= DATE_SUB(CURRENT_DATE, INTERVAL 3 MONTH)
GROUP BY 
    c.customer_id,
    c.customer_name,
    c.email
HAVING SUM(o.total_amount) > 1000
ORDER BY total_spent DESC;

-- 22nd 

Let's move to the next scenario:

You're working for a retail chain store. We have a `products` table and a `sales` table:
- `products` (product_id, product_name, category, unit_price)
- `sales` (sale_id, product_id, sale_date, quantity_sold, store_id)

Question: The management wants to find the top 3 best-selling products (by total quantity sold) in each category for the year 2023. Can you write a query for this?

SELECT *
FROM (
    SELECT 
        p.category,
        p.product_name,
        SUM(s.quantity_sold) as total_quantity,
        DENSE_RANK() OVER (PARTITION BY p.category ORDER BY SUM(s.quantity_sold) DESC) as rank
    FROM sales s
    JOIN products p 
        ON s.product_id = p.product_id
    WHERE s.sale_date >= '2023-01-01' 
    AND s.sale_date < '2024-01-01'
    GROUP BY 
        p.category,
        p.product_name
) ranked
WHERE rank <= 3
ORDER BY 
    category,
    total_quantity DESC;