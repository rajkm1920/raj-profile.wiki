## 🧩 What is Gatling?

Gatling is an open-source load testing tool designed for high performance, scalability, and maintainability. It simulates thousands of concurrent users to test the performance of APIs, web services, and backend systems.

**Key Highlights:**
- Built on Scala, but offers Java DSL support.
- Designed for ease of integration with CI/CD pipelines.
- Provides detailed, visual HTML reports.
- Efficiently manages system resources, even under heavy loads



## ⚙️ Setup Instructions
**1. Prerequisites**
- Java 17 or higher (ensure compatibility with JDK 21 if you’re using virtual threads)
- Maven or Gradle (for dependency management)
- Optional: IDE like IntelliJ IDEA or VS Code



**2. Project Structure**
```Plaintext
gatling-load-test/
├── pom.xml
├── src/
│   ├── test/
│   │   └── java/
│   │       └── simulations/
│   │           └── CollectionServiceSimulation.java
```



**3. Add Gatling Dependencies**
```Xml
<dependencies>
  <dependency>
    <groupId>io.gatling</groupId>
    <artifactId>gatling-app</artifactId>
    <version>3.13.5</version>
  </dependency>
  <dependency>
    <groupId>io.gatling.highcharts</groupId>
    <artifactId>gatling-charts-highcharts</artifactId>
    <version>3.13.5</version>
  </dependency>
  <dependency>
    <groupId>com.github.javafaker</groupId>
    <artifactId>javafaker</artifactId>
    <version>1.0.2</version>
  </dependency>
  <dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-all</artifactId>
    <version>4.1.119.Final</version>
  </dependency>
</dependencies>
```
**Maven Plugin for executing test scenarios:**



```Xml
<plugin>
    <groupId>io.gatling</groupId>
    <artifactId>gatling-maven-plugin</artifactId>
    <version>4.16.1</version>
    <configuration>
        <simulationClass>com.test.java.simulation.CollectionServiceSimulation</simulationClass>
    </configuration>
</plugin>
```





## 📝 Writing a Simulation



Create a test scenario to simulate user load. Here's a basic example for a collection endpoint:



```Java
public class CollectionServiceSimulation extends Simulation {



  HttpProtocolBuilder httpProtocol = http
    .baseUrl("http://localhost:8080")
    .acceptHeader("application/json");



  ScenarioBuilder scenario = scenario("Stress Test Collection API")
    .repeat(1000).on(
      exec(http("Fetch Collection Status")
        .get("/collection/status")
        .header("Content-Type", "application/json")
        .header("Authorization", "Bearer <token>")
        .check(status().is(200)))
    );



  {
    setUp(scenario.injectOpen(atOnceUsers(100)))
      .protocols(httpProtocol);
  }
}
```



Customize:
- _atOnceUsers(100)_: simulate 100 concurrent users
- _repeat(1000)_: loop requests per user
- You can also experiment with ramp-up scenarios (_rampUsers_, _constantUsersPerSec_, etc.)



### 💻 View the simulation code here:  
👉 [Simulation Code]([https://github.com/FedEx/eai-3541247-mwi-delivery-service/blob/feature/performance_test_DO_NOT_DELE…](https://github.com/FedEx/eai-3541247-mwi-delivery-service/blob/feature/performance_test_DO_NOT_DELETE/src/main/java/com/fedex/mwi/delivery/service/simulation/DepotCodeSimulation.java))



## ▶️ Running the Tests



**Using Maven:**
```Bash
mvn gatling:test
```
**Output:**
- A detailed HTML report will be generated under `target/gatling/<xxxxsimulation-yyyymmddhhmmss>/index.html`.



## 📊 Reading Gatling Reports
- **Latency Distribution**: Check response time spread.
- **Failed Requests**: Quickly spot 5xx or timeout errors.
- **Throughput Trends**: Understand how your backend handles sustained traffic
- **Monitor CPU/memory** under load (especially with virtual threads).



## 📊 Gatling Performance Comparison — Before vs After Virtual Thread Activation



| Microservice Name | Metric | Before | After | Improvement/Observation |
| :--- | :--- | :--- | :--- | :--- |
| **MWI Collection Service** | Error Rate (%) | 62% | 0%| ✅ Drastic drop in failed request — fewer timeouts/closed connection exceptions under load |
|   | CPU Usage (%) | 100% | 35%| 🔧 Less overhead during concurrency due to use of Virtual Threads |
|   | Memory Usage (MB) | 210MB | 205MB | ⏬ Slight reduction due to virtual stack frames. Not a significant improvement |
|   | Avg Response Time & Request per sec | - | - | Overall avg response time is ~ 400-500 ms, without error/exception handles around 200 req/sec |
|   | _**Conclusion**_ | - | - | _As per execution results, the calculated request CPU is 0.5 with limit of 0.7 and memory of 1GB per instance._ |
| **MWI Delivery Service** | Error Rate (%) | 92% | 0%| ✅ Drastic drop in failed request — fewer timeouts/closed connection exceptions under load |
|   | CPU Usage (%) | 100% | 40%| 🔧 Less overhead during concurrency due to use of Virtual Threads |
|   | Memory Usage (MB) | 250MB | 220MB | ⏬ Slight reduction due to use of redis cache & virtual stack frames |
|   | Avg Response Time & Request per sec | - | - | Overall avg response time is ~ 500-600 ms, without error/exception handles around 200 req/sec |
|   | _**Conclusion**_ | - | - | _As per execution results, the calculated request CPU is 0.5 with limit of 0.7 and memory of 1GB per instance._ |
| **MWI API Gateway Service** | _**Conclusion**_ | - | - | _As per execution results, it has been observed that API gateway did not restarted or killed with given load without use of Virtual Threads. Hence, the calculated request CPU is 0.3 with limit of 0.5 and memory of 512MB per instance. But it has been observed that there are few ClosedChannel exception where we are doubting it can due to rate limiter implementation at ingress level. This needs to be confirm with Infra team._ |



## 🌟 Quick Links



- [Gatling Java DSL Docs](https://gatling.io/docs/gatling/reference/current/core/java/)
- [Latest Maven Central Releases](https://search.maven.org/search?q=g:io.gatling)
- [Gatling injection principles](https://docs.gatling.io/concepts/injection/)
- [ClosedChannelException link]([https://stackoverflow.com/questions/75551983/getting-j-n-c-closedchannelexception-while-running-tes…](https://stackoverflow.com/questions/75551983/getting-j-n-c-closedchannelexception-while-running-tests-in-gatling-java))