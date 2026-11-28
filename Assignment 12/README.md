# Assignment 12 — Application Performance Monitoring with Prometheus and Grafana (Part 2)

**Course:** SFWE 510 — Cloud Native Software Engineering  
**Project:** *Spring Microservices in Action* (2nd Edition), Chapter 12  
**Repository:** [SFWE-510-Assignments](https://github.com/vjimenez6569/SFWE-510-Assignments)  
**Location:** `Assignment 12/`

## About

This assignment focuses on implementing application performance monitoring in a microservices architecture using **Spring Boot Actuator**, **Micrometer**, **Prometheus**, **Grafana**, and **Apache JMeter**.

The application consists of several main services and technologies:

- **Organization Service:** Manages organization information and exposes application performance metrics.
- **Licensing Service:** Manages licensing information, communicates with the Organization Service, and serves as the target of the performance test.
- **Authentication Service:** Provides OAuth2 authentication and generates access tokens for protected endpoints.
- **Spring Boot Actuator:** Exposes application health and performance metrics through HTTP endpoints.
- **Micrometer:** Collects application metrics and exposes them in a format supported by Prometheus.
- **Prometheus:** Periodically collects and stores application performance metrics.
- **Grafana:** Provides dashboards for visualizing application performance and resource utilization.
- **Apache JMeter:** Simulates concurrent users and measures application performance under load.

The assignment demonstrates several features:

- **Application Monitoring:** Exposes application metrics through Spring Boot Actuator.
- **Metrics Collection:** Uses Prometheus to periodically collect metrics from the microservices.
- **Performance Visualization:** Uses Grafana to visualize CPU utilization, JVM memory consumption, system load, and other application metrics.
- **Authenticated Requests:** Uses OAuth2 access tokens to access protected microservice endpoints.
- **Stress Testing:** Uses Apache JMeter to simulate concurrent users accessing the Licensing Service.
- **Performance Analysis:** Examines application behavior before, during, and after a stress test.

The application also uses **Spring Cloud Config Server** for centralized configuration, **Netflix Eureka** for service discovery, **PostgreSQL** for persistent data storage, **Kafka** for asynchronous messaging, and **Redis** for distributed caching.

## Prerequisites

Make sure the following are installed:

- Java 11
- Apache Maven
- Docker Desktop
- Git
- Postman (for API testing)
- Apache JMeter (for performance testing)

Prometheus and Grafana are deployed using Docker Compose and do not require separate installations.

### Verify Java and Maven

Open PowerShell and run:

```powershell
java -version
mvn -version
```

Both should indicate Java 11.

If Maven is using a different Java version, update the environment variables:

```powershell
$env:JAVA_HOME = "C:\Program Files\Java\jdk-11.0.32"
$env:Path = "$env:JAVA_HOME\bin;$env:Path"
```

### Install Apache JMeter

Download Apache JMeter from:

[Apache JMeter Downloads](https://jmeter.apache.org/download_jmeter.cgi)

Download the binary ZIP file and extract it to a local directory.

Navigate to the `bin` directory and execute:

```powershell
.\jmeter.bat
```

This launches the Apache JMeter graphical interface.

## Run the Application

Run all commands from the Part 2 project directory unless otherwise specified.

### 1. Build the Application

Make sure Docker Desktop is running, then execute:

```powershell
mvn clean package dockerfile:build
```

This builds the Maven modules and Docker images.

### 2. Start Docker Containers

```powershell
docker compose -f docker/docker-compose.yml up -d
```

Allow approximately 1–2 minutes for the services to start. Some infrastructure services may require additional time.

Docker Compose starts the application's microservices along with PostgreSQL, Config Server, Eureka, Authentication Service, Kafka, Redis, Elasticsearch, Logstash, Kibana, Zipkin, Prometheus, and Grafana.

### 3. Verify Containers

```powershell
docker compose -f docker/docker-compose.yml ps
```

Verify that all required containers are running.

To examine the Licensing and Organization Service logs:

```powershell
docker compose -f docker/docker-compose.yml logs --tail=50 licensingservice organizationservice
```

To examine the Prometheus and Grafana logs:

```powershell
docker compose -f docker/docker-compose.yml logs --tail=50 prometheus grafana
```

If any service fails to start, examine its container logs for errors.

### 4. Access the Services

| Service | URL / Port |
|---|---|
| Config Server | http://localhost:8071 |
| Eureka Server | http://localhost:8070 |
| Gateway Server | http://localhost:8072 |
| Licensing Service | http://localhost:8080 |
| Organization Service | http://localhost:8081 |
| Authentication Service | http://localhost:8082 |
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3000 |
| Elasticsearch | http://localhost:9200 |
| Kibana | http://localhost:5601 |
| Zipkin | http://localhost:9411 |

## Prometheus and Grafana Configuration

### 1. Prometheus Configuration

Prometheus is used to collect and store time-series metrics generated by the microservices.

The configuration file is located at:

```text
docker/prometheus.yml
```

The following configuration is used:

```yaml
global:
  scrape_interval: 5s
  evaluation_interval: 5s

scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: ["localhost:9090"]

  - job_name: "licensing-service"
    metrics_path: "/actuator/prometheus"
    static_configs:
      - targets: ["licensingservice:8080"]

  - job_name: "organization-service"
    metrics_path: "/actuator/prometheus"
    static_configs:
      - targets: ["organizationservice:8081"]
```

The `scrape_interval` determines how frequently Prometheus retrieves metrics from its configured targets.

For this assignment, Prometheus collects metrics every five seconds.

The configuration defines three scrape jobs:

- **Prometheus:** Collects metrics about Prometheus itself.
- **Licensing Service:** Collects application metrics from the Licensing Service.
- **Organization Service:** Collects application metrics from the Organization Service.

The microservices are accessed using their Docker Compose service names because they are connected to the same Docker network.

### 2. Docker Compose Configuration

The following services were added to:

```text
docker/docker-compose.yml
```

```yaml
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prometheus_data:/prometheus
    networks:
      - backend

  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    ports:
      - "3000:3000"
    volumes:
      - grafana_data:/var/lib/grafana
    depends_on:
      - prometheus
    networks:
      - backend
```

The following named volumes were also added to the existing volume definitions:

```yaml
volumes:
  prometheus_data:
  grafana_data:
```

The Prometheus volume stores collected application metrics.

The Grafana volume stores dashboards, data source configurations, and application settings.

Both services are connected to the existing `backend` Docker network.

### 3. Start Prometheus and Grafana Independently

Prometheus and Grafana can also be started before launching the remaining microservices:

```powershell
docker compose -f docker/docker-compose.yml up -d prometheus grafana
```

Verify that both containers are running:

```powershell
docker compose -f docker/docker-compose.yml ps
```

Prometheus and Grafana are accessible at:

```text
http://localhost:9090
http://localhost:3000
```

The microservice targets may initially appear as `DOWN` in Prometheus because the remaining application containers have not been started.

## Spring Boot Actuator and Micrometer Configuration

### 1. Spring Boot Actuator

Spring Boot Actuator provides endpoints that expose information about the application's health and performance.

The following dependency is already included in the Licensing and Organization services:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

Actuator provides access to several types of application information, including:

- Application health
- CPU utilization
- JVM memory consumption
- Active threads
- Garbage collection
- HTTP request statistics
- Database connection pools
- Application uptime

### 2. Micrometer Prometheus Registry

Micrometer provides a framework for collecting application metrics and integrating with monitoring systems such as Prometheus.

The following dependency was added to the Licensing and Organization services:

```xml
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
```

The dependency was added to the following files:

```text
licensing-service/pom.xml
organization-service/pom.xml
```

The Micrometer Prometheus registry allows application metrics to be exposed in a format that Prometheus can collect.

### 3. Actuator Endpoint Configuration

The following environment variables were added to the Licensing and Organization services in the Docker Compose configuration:

```yaml
MANAGEMENT_ENDPOINTS_WEB_EXPOSURE_INCLUDE: "*"
MANAGEMENT_ENDPOINT_PROMETHEUS_ENABLED: "true"
```

The `MANAGEMENT_ENDPOINTS_WEB_EXPOSURE_INCLUDE` property exposes Actuator endpoints over HTTP.

The `MANAGEMENT_ENDPOINT_PROMETHEUS_ENABLED` property enables the Prometheus endpoint.

Exposing all Actuator endpoints is used for this local assignment. Production applications should restrict exposure to the required monitoring endpoints.

### 4. Security Configuration

The application uses OAuth2 to protect its business endpoints.

The security configuration of the Licensing and Organization services was updated to allow Prometheus to retrieve application metrics without requiring an OAuth2 access token.

The following authorization rule was added before the existing protected endpoint rules:

```java
.antMatchers("/actuator/prometheus").permitAll()
```

This allows Prometheus to periodically collect application metrics while maintaining authentication requirements for the protected business endpoints.

In a production environment, access to monitoring endpoints should also be restricted through appropriate network and security configurations.

## Verify Prometheus Metrics

### 1. Licensing Service

Open the following endpoint:

```text
http://localhost:8080/actuator/prometheus
```

The endpoint displays application metrics in the Prometheus exposition format.

### 2. Organization Service

Open:

```text
http://localhost:8081/actuator/prometheus
```

Verify that the Organization Service also exposes application metrics.

### 3. Examine Application Metrics

The Actuator endpoints expose several metrics, including:

| Metric | Description |
|---|---|
| `process_cpu_usage` | CPU utilization of the Java application |
| `system_cpu_usage` | System CPU utilization |
| `system_load_average_1m` | Average system load over one minute |
| `jvm_memory_used_bytes` | Amount of JVM memory currently used |
| `jvm_memory_committed_bytes` | Amount of memory committed to the JVM |
| `jvm_threads_live_threads` | Number of active JVM threads |
| `jvm_gc_pause_seconds_count` | Number of recorded garbage collection pauses |
| `http_server_requests_seconds_count` | Number of HTTP requests processed |
| `http_server_requests_seconds_sum` | Total time spent processing HTTP requests |
| `hikaricp_connections_active` | Number of active database connections |
| `process_uptime_seconds` | Amount of time the application has been running |

These metrics are periodically collected by Prometheus and can be visualized through Grafana.

### 4. Verify Prometheus Targets

Open:

```text
http://localhost:9090/targets
```

Verify that all three configured targets have a status of `UP`.

| Job | Target | Expected Status |
|---|---|---|
| Prometheus | `localhost:9090` | UP |
| Licensing Service | `licensingservice:8080` | UP |
| Organization Service | `organizationservice:8081` | UP |

A status of `UP` indicates that Prometheus can successfully retrieve metrics from the target.

If a target displays `DOWN`, verify that the corresponding container is running and that its Actuator endpoint is accessible.

### 5. Query Metrics Using Prometheus

Open the Prometheus interface:

```text
http://localhost:9090
```

Execute the following query:

```promql
up
```

This query displays the availability of the configured scrape targets.

To examine application CPU utilization:

```promql
process_cpu_usage
```

To examine JVM memory consumption:

```promql
jvm_memory_used_bytes
```

To examine the HTTP request rate of the Licensing Service, excluding requests made to the Actuator endpoint:

```promql
sum(rate(http_server_requests_seconds_count{
  job="licensing-service",
  uri!="/actuator/prometheus"
}[1m]))
```

Prometheus allows application metrics to be queried directly using Prometheus Query Language (PromQL).

## Grafana Integration

Grafana provides a graphical interface for visualizing the application metrics collected by Prometheus.

### 1. Open Grafana

Navigate to:

```text
http://localhost:3000
```

For a new Grafana installation, the default credentials are:

| Property | Value |
|---|---|
| Username | `admin` |
| Password | `admin` |

Grafana may prompt the user to change the default password after logging in.

### 2. Add Prometheus as a Data Source

In Grafana:

1. Navigate to **Connections → Data sources**.
2. Select **Add new data source**.
3. Select **Prometheus**.
4. Configure the Prometheus server URL.
5. Click **Save & test**.

Use the following configuration:

| Property | Value |
|---|---|
| Name | Prometheus |
| Prometheus Server URL | `http://prometheus:9090` |
| Authentication | No authentication |
| Scrape Interval | `5s` |

The Docker service name `prometheus` is used instead of `localhost` because Grafana and Prometheus are running in separate Docker containers.

A successful connection indicates that Grafana can retrieve metrics from Prometheus.

## Spring Boot System Monitor Dashboard

The Spring Boot 2.1 System Monitor dashboard is used to visualize the performance of the microservices.

The dashboard is available at:

[Spring Boot 2.1 System Monitor — Grafana Labs](https://grafana.com/grafana/dashboards/11378-justai-system-monitor/)

### 1. Import the Dashboard

In Grafana:

1. Navigate to **Dashboards**.
2. Select **New → Import**.
3. Enter the following dashboard ID:

```text
11378
```

4. Click **Load**.
5. Select Prometheus as the data source.
6. Click **Import**.

The dashboard can also be downloaded as a JSON file from Grafana Labs and imported manually.

### 2. Configure the Dashboard

Select the microservice to monitor using the Instance dropdown.

| Service | Instance |
|---|---|
| Licensing Service | `licensingservice:8080` |
| Organization Service | `organizationservice:8081` |

For the performance demonstration, use the following settings:

| Property | Value |
|---|---|
| Instance | `licensingservice:8080` |
| Time Range | Last 5 minutes |
| Refresh Interval | 5 seconds |

### 3. Examine Application Performance Metrics

The dashboard provides several visualizations, including:

- Application uptime
- Application start time
- CPU utilization
- System load average
- JVM heap memory
- JVM non-heap memory
- Garbage collection
- JVM threads
- HTTP request statistics
- HikariCP database connection pool statistics

The dashboard allows application behavior to be monitored before, during, and after a stress test.

## Demonstrate Application Performance Using Apache JMeter

Apache JMeter is used to generate concurrent requests to the Licensing Service.

The objective of the stress test is to demonstrate how increased application activity affects CPU utilization, JVM memory consumption, and other application performance metrics.

### 1. Generate an OAuth2 Access Token

The Licensing Service requires an OAuth2 access token to access its protected business endpoints.

Use Postman to send the following request:

```http
POST http://localhost:8082/oauth/token
```

Under the Authorization tab, select **Basic Auth**.

Use the OAuth2 client credentials configured in the Authentication Service.

The client configuration is defined in:

```text
JWTOAuth2Config.java
```

Under the Body tab, select **x-www-form-urlencoded** and configure:

| Key | Value |
|---|---|
| `grant_type` | `password` |
| `username` | Configured test username |
| `password` | Configured test password |
| `scope` | `webclient` |

The test users are defined in:

```text
WebSecurityConfigurer.java
```

A successful response contains an OAuth2 access token:

```json
{
    "access_token": "<access-token>",
    "token_type": "bearer",
    "refresh_token": "<refresh-token>",
    "expires_in": 43199,
    "scope": "webclient"
}
```

The example above illustrates the expected response structure.

Copy the `access_token` value for use in Postman and Apache JMeter.

### 2. Verify the Licensing Service Endpoint

Before executing the stress test, verify that the endpoint is accessible using Postman.

```http
GET http://localhost:8080/v1/organization/{organizationId}/license/{licenseId}/rest
```

Replace `{organizationId}` and `{licenseId}` with valid IDs from the database.

Under the Authorization tab, select **Bearer Token** and enter the generated access token.

A successful request should return `200 OK` along with the license information.

This verifies that the endpoint and authentication token are valid before generating additional requests.

### 3. Create the JMeter Test Plan

Launch Apache JMeter by executing:

```powershell
.\jmeter.bat
```

Right-click **Test Plan** and select:

**Add → Threads (Users) → Thread Group**

Configure the Thread Group as follows:

| Property | Value |
|---|---|
| Name | Licensing Service Stress Test |
| Number of Threads (Users) | 20 |
| Ramp-up Period | 10 seconds |
| Loop Count | Infinite |
| Specify Thread Lifetime | Enabled |
| Duration | 60 seconds |
| Startup Delay | 0 seconds |

The Thread Group simulates 20 concurrent users.

The users are gradually introduced over a period of 10 seconds and continuously send requests until the 60-second test duration is reached.

### 4. Configure the HTTP Request

Right-click the Thread Group and select:

**Add → Sampler → HTTP Request**

Configure the following properties:

| Property | Value |
|---|---|
| Name | Get License |
| Protocol | `http` |
| Server Name or IP | `localhost` |
| Port Number | `8080` |
| HTTP Method | GET |
| Path | `/v1/organization/{organizationId}/license/{licenseId}/rest` |

Replace the organization and license IDs with the same values used in the successful Postman request.

### 5. Configure the HTTP Header Manager

Right-click the Thread Group and select:

**Add → Config Element → HTTP Header Manager**

Add the following headers:

| Name | Value |
|---|---|
| Authorization | `Bearer <access-token>` |
| Accept | `application/json` |

The Authorization header allows each simulated user to access the protected Licensing Service endpoint.

Access tokens should not be committed to the repository.

### 6. Add Results Listeners

Right-click the Thread Group and select:

**Add → Listener → Summary Report**

Additionally, add:

**Add → Listener → View Results Tree**

The JMeter test plan should have the following structure:

```text
Test Plan
└── Licensing Service Stress Test
    ├── HTTP Request — Get License
    ├── HTTP Header Manager
    ├── Summary Report
    └── View Results Tree
```

The Summary Report displays performance statistics collected during the stress test.

The View Results Tree listener displays individual request and response information.

### 7. Verify the Test Configuration

Before executing the full stress test, temporarily configure the Thread Group with the following settings:

| Property | Value |
|---|---|
| Number of Threads | 1 |
| Ramp-up Period | 1 second |
| Loop Count | 1 |
| Specify Thread Lifetime | Disabled |

Execute the test and examine the request in View Results Tree.

Verify that the request returns:

```text
Response Code: 200
Error Count: 0
```

During the initial verification, the following results were obtained:

| Metric | Result |
|---|---:|
| Response Code | 200 |
| Load Time | 148 ms |
| Connection Time | 19 ms |
| Latency | 146 ms |
| Error Count | 0 |

After verifying the request, restore the original Thread Group configuration.

Disable View Results Tree before executing the stress test because storing individual responses consumes additional memory and may affect the test results.

Clear the previous test results using **Run → Clear All**.

## Execute the Stress Test

### 1. Establish Baseline Performance

Open the Grafana dashboard and select the Licensing Service instance.

Allow Prometheus to collect approximately one minute of metrics before starting the stress test.

Examine the application's baseline performance, including:

- System CPU utilization
- Java process CPU utilization
- JVM heap memory consumption
- System load average
- Active JVM threads

These metrics provide a reference for comparing application performance during the stress test.

### 2. Generate Concurrent Requests

Start the JMeter test using the green Start button.

JMeter begins generating requests to the Licensing Service according to the configured Thread Group.

While the test is running, examine the Grafana dashboard.

Prometheus continues collecting application metrics every five seconds, allowing changes in application performance to be visualized.

### 3. Observe Application Recovery

After the stress test finishes, continue monitoring the Grafana dashboard for approximately 30–60 seconds.

Observe how CPU utilization and system load change after the additional requests are no longer being generated.

### 4. Examine the JMeter Summary Report

After the test finishes, navigate to the Summary Report in JMeter.

The Summary Report displays the following performance statistics:

| Metric | Description |
|---|---|
| Samples | Total number of requests executed |
| Average | Average response time in milliseconds |
| Min | Minimum response time |
| Max | Maximum response time |
| Std. Dev. | Variation in response times |
| Error % | Percentage of failed requests |
| Throughput | Number of requests processed per unit of time |
| Received KB/sec | Amount of data received per second |
| Sent KB/sec | Amount of data sent per second |

These statistics can be used to examine the application's performance under concurrent workloads.

## Performance Test Results

### 1. Apache JMeter Results

During the initial stress test, Apache JMeter simulated up to 20 concurrent users over a period of 60 seconds.

The following results were obtained:

| Metric | Result |
|---|---:|
| Concurrent Users | 20 |
| Ramp-up Period | 10 seconds |
| Test Duration | 60 seconds |
| Total Requests | 65,787 |
| Average Response Time | 16 ms |
| Minimum Response Time | 6 ms |
| Maximum Response Time | 158 ms |
| Standard Deviation | 5.37 ms |
| Error Rate | 0.00% |
| Throughput | 1,096.2 requests/sec |
| Received KB/sec | 737.26 |
| Sent KB/sec | 686.18 |

The Licensing Service processed 65,787 requests without any reported errors.

The average response time was 16 milliseconds, and the application processed approximately 1,096 requests per second.

These results demonstrate the application's ability to process concurrent authenticated requests in the local testing environment.

### 2. CPU Utilization

Grafana displayed a noticeable increase in CPU utilization during the stress test.

The following CPU measurements were observed:

| Metric | Before Test | Peak | After Test |
|---|---:|---:|---:|
| System CPU Usage | 0.60% | 73.5% | 0.51% |
| Java Process CPU Usage | 0.014% | 27.2% | 0.014% |

System CPU usage represents the CPU utilization reported by the monitored environment.

Process CPU usage represents the CPU utilization of the monitored Java application.

Both metrics increased during the stress test and returned to approximately their original levels after the test finished.

### 3. JVM Heap Memory

The stress test also caused noticeable changes in JVM heap memory consumption.

The following peak memory values were observed during the displayed monitoring period:

| Memory Pool | Peak Usage |
|---|---:|
| G1 Eden Space | 656 MiB |
| G1 Old Generation | 221 MiB |
| G1 Survivor Space | 40 MiB |

The G1 Eden Space graph displayed several increases and decreases in memory consumption during the stress test.

As the Licensing Service processed incoming requests, Java allocated memory for new objects.

The subsequent decreases in memory consumption are consistent with Java's garbage collection mechanism reclaiming memory occupied by objects that are no longer needed.

### 4. System Load Average

The system load average also increased during the stress test.

| Metric | Value |
|---|---:|
| Reported CPU Core Count | 28 |
| Minimum Load Average | 0.0181 |
| Maximum Load Average | 12.6 |
| Latest Recorded Load Average | 7.52 |

The load average gradually decreased after the stress test finished.

Unlike instantaneous CPU utilization, the load average represents system activity over a period of time and does not immediately return to its baseline value.

### 5. Performance Analysis

The stress test demonstrated how Prometheus and Grafana can be used to monitor application performance under increased workloads.

The Licensing Service processed a significant number of requests without any reported failures.

Grafana displayed increases in CPU utilization, system load, and JVM memory activity while the stress test was running.

After the test finished, CPU utilization returned to approximately its original level.

These results demonstrate the usefulness of application monitoring tools for identifying changes in resource utilization and examining application behavior under load.

The results represent the initial test performed in the local development environment and may vary depending on available hardware resources, application configuration, caching, and the number of concurrent users.

The test demonstrates application performance under the configured workload rather than establishing the maximum capacity of the application.

## Stop the Application

To stop and remove the containers:

```powershell
docker compose -f docker/docker-compose.yml down
```

To start them again:

```powershell
docker compose -f docker/docker-compose.yml up -d
```

The named Docker volumes preserve Prometheus metrics and Grafana configurations between application restarts.

## Reset Prometheus and Grafana

To reset the monitoring environment and remove previously collected metrics and dashboard configurations, first stop the application:

```powershell
docker compose -f docker/docker-compose.yml down
```

Verify the names of the Docker volumes:

```powershell
docker volume ls
```

If the Docker Compose project uses the default `docker` project name, remove the monitoring volumes:

```powershell
docker volume rm docker_prometheus_data docker_grafana_data
```

Removing these volumes deletes:

- Previously collected Prometheus metrics
- Grafana data source configurations
- Imported Grafana dashboards
- Grafana login and application settings

Start Prometheus and Grafana again:

```powershell
docker compose -f docker/docker-compose.yml up -d prometheus grafana
```

This allows the monitoring configuration to be demonstrated again from a clean environment.

The database and other application volumes are not removed by the volume removal command.

## Rebuild After Changes

After modifying Java source code, Maven dependencies, or security configurations, rebuild the application:

```powershell
mvn clean package dockerfile:build
```

Then recreate the containers using the updated images:

```powershell
docker compose -f docker/docker-compose.yml up -d --force-recreate
```

If only the Prometheus configuration was modified, recreate the Prometheus container:

```powershell
docker compose -f docker/docker-compose.yml up -d --no-deps --force-recreate prometheus
```

If only the Licensing and Organization services need to be recreated:

```powershell
docker compose -f docker/docker-compose.yml up -d --no-deps --force-recreate licensingservice organizationservice
```

Verify that Prometheus can still retrieve metrics from the updated microservices:

```text
http://localhost:9090/targets
```

All configured targets should have a status of `UP`.