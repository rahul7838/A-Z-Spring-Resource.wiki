## 

### 1. How would you find which micro-service is breaking 

scenario: Client -> api gateway -> micro-service - 10 micro-service (among 10 which one is breaking)

Answer
Ah, now I understand - you're trying to trace a 500 error back to the specific failing microservice. Here's the step-by-step approach:

1. From Frontend Error (500):
   - Capture the complete API endpoint URL that failed
   - Note the request ID/correlation ID from response headers
   - Check the response body for any error codes/identifiers

2. In API Gateway/Load Balancer Logs:
   - Search by the timestamp + request ID
   - This will show which microservice the request was routed to
   - Look for X-Forwarded headers to trace the request path

3. If using Distributed Tracing:
   - Tools like Jaeger, Zipkin, or AWS X-Ray
   - Use the correlation ID/trace ID from the frontend error
   - This will show the complete request flow across services

4. Check Logs in Likely Services:
   - Start with the service that owns that domain/endpoint
   - Search by correlation ID
   - Look for the same timestamp window

5. Monitoring Dashboards:
   - Check service health dashboards
   - Look for spikes in error rates
   - Check dependent services' health

Do you have distributed tracing implemented in your architecture? That would make this process much more straightforward.



### 2. How would you configure 1 database for write and replica database for read in spring boot

### 3. How would you manage database connection?

### 4. How would openfeign manage load balancing for micro-service to micro-service communication

### 5. How would you implement interceptor & filter in spring boot.

### 6. Why do not we use other API gateway like Azure or AWS gateway compared to Spring Cloud Gateway.

### 7. Fan-out in Kafka

### 8. What is observability

### 9. 


