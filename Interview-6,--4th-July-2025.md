# LTTS
1. How to configure multiple database to web app.
2. How would you configure other server to spring boot. like jetty instead of tomcat.


# Zeko AI
1. How you make your service incident ready?
2. Given u r creating an API with (CRUD) functionality and it is communicating with another service. How will u maintain the quality of service?
3. what is reactive programming and when should u use it ?
4. Why u are good for backend development ?
5. why u want to join this company?
6. what is hashCollision and how to fix it ?
7. what u do to keep urself upto date?
8. How would you continuously improve the code quality?
9. How u will optimise database performance?
10.how EXPLAIN can be used in PostgreSQL, pg_stat_statements, enable slow query logging?

# Privecera

1. public static void main() {
     this.somefunction()
}

public int somefuntion() {

try {
 throw RuntimeException()
} catch(Exception e) {
System.out.println("exception);
throw Exception
return 4
} finally {
return 20
}
}

2. Internal working of linked Hashmap
3. Sort Hashmap based on the values
4. why do we have constructor in abstract. if we do not instantiate it.
5. **Diamond problem** 


# karat (CITIBANK)
1. How to implement sorting and pagination in spring boot??
2. How to implement implicit navigation in spring boot 
3. how to implement custom action after request is processed and before response is sent.
4. form validation in spring. method level validation
5. 
Section 2

1. Implement singleton pattern

Section 3

1. Given a code snippet walk what are the things u need to improve to make it follow -> OOPs and SOLID principle.
I was not able to fix Open close and Liskosiv substitute principle.

`
// GOOD EXAMPLE - Follows Open-Closed Principle
public abstract class Shape {
    public abstract double calculateArea();
}

public class Rectangle extends Shape {
    private double width, height;
    
    public Rectangle(double width, double height) {
        this.width = width;
        this.height = height;
    }
    
    @Override
    public double calculateArea() {
        return width * height;
    }
    
    public double getWidth() { return width; }
    public double getHeight() { return height; }
}

public class Circle extends Shape {
    private double radius;
    
    public Circle(double radius) {
        this.radius = radius;
    }
    
    @Override
    public double calculateArea() {
        return Math.PI * radius * radius;
    }
    
    public double getRadius() { return radius; }
}

public class Triangle extends Shape {
    private double base, height;
    
    public Triangle(double base, double height) {
        this.base = base;
        this.height = height;
    }
    
    @Override
    public double calculateArea() {
        return 0.5 * base * height;
    }
    
    public double getBase() { return base; }
    public double getHeight() { return height; }
}

// Calculator is now simple and doesn't need modification
public class ShapeCalculator {
    public double calculateArea(Shape shape) {
        return shape.calculateArea();
    }
    
    public double calculateTotalArea(List<Shape> shapes) {
        return shapes.stream()
                    .mapToDouble(Shape::calculateArea)
                    .sum();
    }
}

// Adding new shapes is now easy - just extend Shape
public class Pentagon extends Shape {
    private double side, apothem;
    
    public Pentagon(double side, double apothem) {
        this.side = side;
        this.apothem = apothem;
    }
    
    @Override
    public double calculateArea() {
        return 2.5 * side * apothem;
    }
}

`

# Master card
1. Idempotency in RestAPI, how idempotency achieved in RestAPIs
2. Which method of Rest has idempotency
3. Sealed class and data class
4. Structured concurrency in coroutine.
5. **If you have to create greenfield application. How will you build**
6. **How will you release new web application to production given legacy application already running. release gradually
u need load balancer. divert 5% of traffic to new service. to divert 5% traffic, u can calculate 5% of total traffic and divert it.

Round 2
1. How you authenticate interal microservice communication.
2. Explain JWT
3. Encypted request and response
4. Things to consider while desiging micro-service
3. SQL query with group by and having clause
4. Simple Java stream question

Round 3

1. Migrating web application to other technology what are things needed to consider. 
2. Migrating db to other db lets say mysql to postgresql
3. Problem solving