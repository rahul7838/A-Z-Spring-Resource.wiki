1. How to do api versioning in spring boot.
2. @controller vs @RestController
3. @SpringBootApplication
4. How would you do internationalisation in spring boot application.

# Infogain

1. Kotlin 
2. If I ask u to implement api gateway in spring. How will u do. Tell me the steps.
2.1 Why do we need API Gateway. Why dont we call api directly
3. @controller vs @RestController
4. How we can authenticate and authorise in spring
5. What is Microservice architecture
6. What is circular dependency in Mircoservice and how to resolve it.
7. Stream can be used in kotlin
8. Tell me functional interface: Predicate, Consumer, Supplier
9. How will u make network call in Micro services. RestTemplate vs 3rd party library vs web-client
10. Design pattern used in micro-services
11. What is RPC. What the ways with which we can communicate like https and what more?



# Infogain 2 

1. How to write immutable class
2. Design pattern, How to implement factory patter
3. Sealed class and data class
4. Open and public
5. SOLID principles
6. How to Validate dto field for @post and @put method. Method level security
7. Problem 
```
Country table find all list of country in asc order. India should be at the top.

```
8. Find count of even number from given list of integer. But u can not use == operator.
```
add all the modulus values. Modulus value will be 1 or 0.  
```
9. Define logging mechanism where we can calculate number of api end point hit per day by users. 
```
we can use interceptor or filter to do the same.
```


# EPAM

1. Internal working of Hashset
2. Given a class make it immutable
```
public class Order {

public int id;
public List<Integer> items;

public Order(int id, List<Integer> items) {
this.id = id;
this.items = items;
}

public int getId() {
return this.id
}

public void setId(int id) {
this.id = id
}

}
```
2. Given 2 list. 
```
list1 = {1,3,5,7}
list2 = {2,4,6,8}
using stream 
filter even number, square it and return average of it.
```
3. Given list of rating of children in school. Find the min number of candy required. If the child are adjacent then higher rating child should get more.
ratings[] = {1 2 3 4}

 # Infinite
1. what is Microservice architecture
2. What is API gateway and loadbalancer
3. Annotation used in testing. what is mock and stubbing
4. Thread lifecycle
5. Internal working of HashMap and what is hash-collision
6. Design pattern used in Spring boot
7. Difference between spring boot and spring
8. what is dependency injection
9. what is @Qualifier & @Primary
10. RestTemplate vs webclient
11. Find the unique element using Java 8. 
```

/**
 * List<Integer> list1 = Arrays.asList(1,2,3,4,5)
    List<Integer> list2 = Arrays.asList(5,6,4,8,9,10)
 
    Output = 1,2,3,6,8,9,10
 
 * 
 * /
Hint : Using stream
```
12. When to use ArrayList and LinkedList
13. New features in Java 8
14. What is Optional and why we used them.

# Altimetrik with HR-1

1. what is @Transaction process flow
2. will it work /abc and /abc/{id} id being optional. 
3. Difference between immutable and singleton
4. If we do injection in a class using constructor and setter at the same time. What will happen.
5. Mongo DB
6. Kafka messaging is designed to read only one message. How we can make it read 2 times every message.
7.
```
Print this matrix given an input 5
55555 
54444 
54333 
54322 
54321 

```
8. 

# Altemetrik HR-2
1. Solve using Stream. Given a string  String s = "eeeabbacdccdbfgfgf"; find the count of character. Write the program in online compiler.
2. Write a function which take list of flight and return list in the ascending order sorted by scheduledTime
```
class Flight {
            String name;
            Long scheduledTime;
}

```
3. How to make class immutable. Lets suppose we have a class with field hash map. how will u make it immutable.
4. @Primary, @Qualifier, @ControlAdvice. 
5. How we can do dependency injection. what are the annotations used for dependency injection. Answer By setter and constructor
6. Thread's wait and join. what is the difference.
7. What is the enhancement done to HashMap in java 8. What is the worst time complexity of HashMap.
8. Java 8 feature. 
9. What is Functional interface.
10. what if 1 functional interface extend another functional interface. Answer: It will give compile time error.
11. Optional
12. 

# GSPAN Baner
1. Stream apis
```
String s = "Test Java Example"
1. Find the count of character
2. Find 2nd most repeated character
3. Order in ascending order of Character. a -> b -> c (Use TreeMap)
4. 2nd least frequent element
5. what are the changes done in Hashmap in java 8
6. what are the memory optimisation done in java 8
```

2. What are the design pattern u have used in Micro-service
3. What in kafka we have read the message but the it result in error. can we read it again.
4. Have u implemented amazon SNS
5. How did u check the logs or manages the log of the spring application. E.g. Splunk 
6. How you have implemented the authentication in your application. How oauth2 works.
7. Design pattern  u have used in code.
8. Dependency injection. what are used case for constructor injection and setter injection
9. If one micro service return error how do u manage or propagate that error. 
10. How u test apis 
11. For multi threading which framework u have used. CompletableFuture, Future, Callable. Methods used in executor framework.
12. How to make map read only. Meaning u cannot change or update the value of map.

# EPAM - 2nd round

1. Best practices for Rest APis.
2. What is Rest 
3. we want to put Some class as hashmap key. what need to be taken care. Ans. Make it immutable.
4. what is domain driven in backend apis.
5. what is lifecycle of bean. how to manage them.
6. What are the advantages of using spring boot. How does it help in scaling. 
7. How to select sql or nosql database. (Read about CAP Theorem)
8. how to improve the performance of database. (Index and what else)
9. What are the ways of dependency injection. Which one would u prefer and y?
10. What is Spring IOC. 
11. Which Micro-services pattern u are aware?
12. List Java 8 features.
13. Stream terminal operator and normal operator difference. 
14. TreeMap vs HashMap. Can we have custom sorting in TreeMap.
15. Write problem asked
```
Given a List<List<String>(accounts) where List<String> represent account. The account 1st index is always name and remaining element is emails. Merge the 2 account such that name is common and at-least 1 common email.
For example. 
[
["rahul", rahul1@gmail.com, rahul_internal@gmail.com],
["rahul", rahul1@gmail.com, rahul_error@gmail.com],
[Mira, mira@gmail.com],
["rahul", rahul_somethingelse@gmail.com]
]


```
16. Difference between functional interface and normal interface. Can functional interface have default and static method.
17. Please tell about Testing pyramid.
18. How would you write a unit test case for a given class.
19. Which framework do u use for testing in your application
20. what are the things u check in ur CI-CD pipeline.
21. Pros and cons of using micro-service and monolithic service.
22. 

# HR has porvided following docs for preparation.
For 1st round 
First round Skills - CoreJava Concepts, Java8 coding, stream api,Hushmaps, java8 features, Exceptjon Handling, Memory Management (may be), Java Collections, multithreading, oops concepts, serialisations(may be), Garbage Collector, Volatile Keyword knowledge, solid principals.  Please look into this things in first round of discussion.

For 2nd round

![doc1](https://github.com/user-attachments/assets/5122fe78-5b4a-4550-ac67-e08d1d5687f4)
![doc3](https://github.com/user-attachments/assets/0a8ff344-5d33-407b-84b1-5bb130aee90d)
![doc4](https://github.com/user-attachments/assets/bf0f58e7-756a-4519-b38e-55dc9ce45a86)
![doc5](https://github.com/user-attachments/assets/d4d46a59-6acd-45f5-a027-d6e8adefe942)
![doc2](https://github.com/user-attachments/assets/33c2d531-502e-4a48-9031-ee871e1b7631)


