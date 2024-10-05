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


