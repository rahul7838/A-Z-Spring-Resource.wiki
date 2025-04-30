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
10. how to prevent a singleton class from being duplicated when it goes through serialization and deserialization.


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
Next attempt
L1
1. How is @Component different from @Bean. Can we put @Component in place of @Service. what @Configuration required. Lifecylce of Bean
2. Given list of emp

L2
Given millions of record of employee.Employee having field id, name. Find all duplicates record 
1. Using Java code.
2. Write SQL query.

## BarRaiser (Geek Trust) (Tesco)

 Spring related question
1. Different Scope in Spring (Singleton, prototype, Session and more)
2. ConditionalBean. 
   lets we have in application.yaml
mongoTemplate
elasticTemplate
we want create Bean when in properties file
mongo.enable = true
elastic.enable=true
how can we do that

3. What is AutoConfiguration in Spring 
4. Bean lifecycle, 

Docker- Docker file component: Base Image, env variables, jar file path, 
how would u manage secret in docker: we can create env variable and keep secret in server. and read from docker file.
How would u manage communication in docker: Using docker componse. else we need to create networking manually.

Kafka: What is partitionKey, 
2. Given 5 partition in a topic
6 consumer in a consumer group
how would partition map to consumer.
3. If a consumer fails in consumer group. What will happen to that task. 
4. 

Java 8: ConcurrentHashMap can be used for concurrent modification exception.
2. How to make class immutable.
3. what are the algorithms used by GC.
4. what are memory changes done in Java 8.
5. final, finally, finalize
6. multiple threads share the same heap memory or have different heap memory.
7. Define Custom checked and unchecked exception. what class would u extend. 


Micro-service: How Load balancer works, Saga pattern(sending compensating transaction.)

SOLID : Difference between Dependency injection and dependency inversion.

Create an Rate-limiting API. At most a single user can get 5 token in 1sec. 

boolean assignToken(String userId) 

## Apexon

1. AWS: what are the ways to deploy user application in cloud AWS
2 what would be the endpoint that we have after deployed to the cloud.
3. what are different service of AWS
4. 


## Citi
Spring boot
1. Can we have different application context
2. What is the lifecycle of spring container 
3. When should property for database is initialised. what if I want to fetch property from  other service and database.  
4. we have different env properties when does it initialise. what if we want to fetch it from 3rd party service.
5. How to store secrets in spring boot. we dont want to expose to developer.
6. Why database give duplicate entry despite database does not haiving it.
7. Do u understand functional and procedural in SQL. What are Triggers?
8. Can we have multiple application context.
--------------------------
1. How to configure dynamic properties in spring boot?
2. How to setup externalisation of property configuration in spring boot? using 3rd server to configure the property
3. How to manage the secrets in spring boot ? 3rd party api token, database username and password
4. Startup lifecycle of Spring application?
5. Spring bean lifecycle.

Direct Citi bank interview 
1. Kafka heavy. Prepare indepth for kafka.
2. Get data from warehousing. Get millions of messages from kafka process and send it for consumption to other service.(bascially kafka consumer)
3. What is the throughput latency of kafka messages.

Direct citibank different team
1. Kafka - what is consumer group
2. Kafka use cases
3. why we override equals and hashcode?
4. what is hash collision.
5. what if we insert element in the middle of the array. what about Array.copy(), System.arrayCopy.
6. what is load balancer?
7. how we distribute load?
8. Should we create multiple thread using executor or we should scale it horizontally.
9. How we find the most optimal number of thread for thread executor.
10. What is the max size of load that we can send to kafka.
11. Share one production incident you have handled in ur past project.


Java
1. How can we define number of fork join pool.
2. How ForkJoinPool works in java. when it created and other things related to forkJoinpool.
3. Parallel stream. Spliterator.
4. Weak-Reference in java.
5. PLSQL? db component ?
6. Create list of unique person. Given a list of person. Consider it as new development. 
7. Thread vs Process
8. Concurrency vs Parallelism
9. Dependency injection.

MicroService
10. Different caching strategy. Why do we need caching. 
11. Explain micro-service architecture of ur application.
12. What is Docker? 
13. 
 
## EPAM

1. cascade and fetch in hibernate 
2. Compare which one to use Kafka VS RabbitMQ vs Conventional Messaging system.
3. How will you migrate from SQL to NoSQL
4. How did you achieve 300ms response time in your system.
5. Producer and consumer configuration u need to do for kakfa
6. Write a code to create endpoints in Rest using controller 
7. Write test cases for the same.
8. How will you create swagger documentation for the api endpoint. How testing team or business can see that contract. all response code and stuff.
9. What CAP theorem
10.ACID, SOLID principles.
11.If we dont want to use API gateway micro-service. How could I create other design.
12.Filter and Interceptor.
13.Transaction propagation and  isolation level
14. Saga pattern. How it works. (He was not convinced with my answer).
15. what you use for data tracing. I said cloud watch. what else?
16. map reduce in Mongo DB.

## XBorg
1. How would you implement a system that tracks request flows end to end in an event driven system and why is it important to do this?
2. How would you ensure read after write consistency in a database system with eventually consistent read replication enabled, without diminishing the benefits of read performance provided by the replicas?

## VIMO

1. Difference between ClassNotFound Exception vs CLass Def not found exception
2. What is concurrentModification Exception
3. How concurrent Data structure work internally
4. Stream related questions.
5. which injection is better setter vs constructor.


