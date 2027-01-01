# **Software Architecture & System Design — Engineering Notes**

I've reorganized your notes into a more comprehensive technical reference, preserving the original Geo-search API example while expanding the concepts behind each architectural decision.

I've also made a distinction between three things:

1. **Architectural principles:** General concepts that apply to many software systems.
2. **Design decisions:** Choices you need to make when designing a particular system, along with their trade-offs.
3. **Implementation considerations:** Practical techniques, technologies, algorithms, and patterns that help implement those decisions.

One important principle to keep in mind throughout these notes:

> There is rarely a universally correct architectural decision. Good software architecture is about making decisions that satisfy the system's requirements while understanding their trade-offs, operational costs, and future consequences.

# **Part 1 — Foundations of Software Architecture**

## **1. Functional and Non-functional Requirements**

Before designing a software system, identify its functional and non-functional requirements.

### **1.1 Functional Requirements (FR)**

Functional requirements describe **what the system must do**.

They define the capabilities, operations, and business rules of a software product.

For example, for a Geo-search API service:

- Customers can register and obtain API keys.
- Customers can search for geographical locations.
- Customers can retrieve location details.
- Customers can purchase usage plans.
- Customers can view their API usage and billing history.
- The system calculates the cost of each API request.
- Customers can recharge their wallets.

Functional requirements are generally expressed as features, use cases, and business rules.

### **1.2 Non-functional Requirements (NFR)**

Non-functional requirements describe **how well the system must perform its functions** and what characteristics it must maintain.

Examples:

| Requirement     | Description                                                                                    |
| --------------- | ---------------------------------------------------------------------------------------------- |
| Scalability     | Ability to handle increasing workloads by adding resources or improving resource utilization.  |
| Reliability     | Ability to consistently perform its intended functions over a specified period.                |
| Availability    | Percentage of time the system remains accessible and operational.                              |
| Performance     | How efficiently the system responds to requests and processes workloads.                       |
| Security        | Ability to protect data, resources, and operations against unauthorized access and attacks.    |
| Maintainability | How easily the system can be modified, extended, and repaired.                                 |
| Observability   | Ability to understand the internal state of a system through its external outputs.             |
| Fault tolerance | Ability to continue providing an acceptable level of service despite component failures.       |
| Durability      | Ability to preserve data against failures and data loss.                                       |
| Consistency     | Guarantees about when and how changes to data become visible to different parts of the system. |

**Important distinctions:**

- Reliability and fault tolerance are related, but they are not synonyms. Fault tolerance is one of the techniques used to improve reliability.
- Availability and reliability are also different. A system can be highly available but occasionally return incorrect results.
- Scalability and performance are different. A system can be fast under low load but fail to scale when the number of users increases.

### **1.3 How NFRs Affect Functional Requirements**

Non-functional requirements can significantly influence functional requirements and their implementation.

For example:

Suppose a customer requests a Geo-search API and expects each request to be billed.

The functional requirement is straightforward:

1. Receive an API request.
2. Process it.
3. Calculate its cost.
4. Charge the customer.

However, non-functional requirements introduce additional considerations:

- What happens if the billing service becomes unavailable?
- Can the API still process requests?
- How do we prevent duplicate charges when clients retry requests?
- How do we maintain accurate billing across multiple application instances?
- How do we handle millions of requests without overwhelming the database?

Consequently, a seemingly simple functional requirement can introduce substantial architectural complexity.

**Recommended reading:**

- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html?utm_source=chatgpt.com) — A comprehensive framework for evaluating architectural decisions.
- [Google SRE Book](https://sre.google/sre-book/table-of-contents/?utm_source=chatgpt.com) — Reliability engineering, availability, monitoring, and operational practices.

## **2. System Design Is a Collection of Decisions**

Software architecture is not simply about selecting a programming language, framework, database, or infrastructure provider.

It is a collection of decisions that determine how a software system is structured, behaves, operates, and evolves.

These decisions exist at different levels of abstraction.

**High-level architectural decisions:**

- Monolithic architecture vs. microservices.
- SQL vs. NoSQL.
- Synchronous vs. asynchronous communication.
- Stateful vs. stateless authentication.
- Single-region vs. multi-region deployment.
- Strong consistency vs. eventual consistency.

**Low-level implementation decisions:**

- Which data structure should be used for API key lookups?
- Should a frequently accessed value be cached?
- Should a database query use an index?
- Should a request handler return a pointer or a value?
- Should a Redis operation use a Lua script?
- Should an HTTP client have a connection pool?

An important observation is that low-level implementation details can influence high-level architectural decisions.

For example, if you need to invalidate API keys immediately across multiple application instances, your authentication architecture must account for shared state or a distributed invalidation mechanism.

### **2.1 Architecture Trade-offs**

Every architectural decision introduces trade-offs.

Consider choosing between Redis and an in-memory cache:

| Consideration            | In-memory cache        | Redis                               |
| ------------------------ | ---------------------- | ----------------------------------- |
| Access latency           | Very low               | Higher due to network communication |
| Shared between instances | No                     | Yes                                 |
| Data persistence         | Usually no             | Configurable                        |
| Invalidation             | Local to each instance | Centralized or distributed          |
| Operational complexity   | Low                    | Higher                              |
| Memory utilization       | Application memory     | Separate infrastructure             |

The correct choice depends on requirements, not simply performance benchmarks.

## **3. Distributed Systems and Network Fallacies**

When designing distributed systems, developers must understand that network communication is fundamentally different from calling a local function.

A local function call usually has predictable execution characteristics. A network request can experience:

- Latency.
- Packet loss.
- Connection failures.
- Timeouts.
- Partial failures.
- Network partitions.
- Duplicate requests.
- Out-of-order message delivery.

A particularly important concept is the **Eight Fallacies of Distributed Computing**.

These are assumptions that developers often make about networks but that are not necessarily true.

1. The network is reliable.
2. Latency is zero.
3. Bandwidth is infinite.
4. The network is secure.
5. Topology does not change.
6. There is one administrator.
7. Transport cost is zero.
8. The network is homogeneous.

For example, suppose your API receives a payment request and sends a request to an external payment provider.

The provider processes the payment, but the response never reaches your server because of a network failure.

Your application cannot automatically conclude that the payment failed.

The payment might have succeeded even though your application received a timeout.

This is why distributed systems need concepts such as:

- Timeouts.
- Retries.
- Idempotency.
- Circuit breakers.
- Message queues.
- Dead-letter queues.
- Reconciliation processes.

**Recommended reading:**

- [Fallacies of Distributed Computing](https://en.wikipedia.org/wiki/Fallacies_of_distributed_computing?utm_source=chatgpt.com)
- [Azure Architecture Patterns](https://learn.microsoft.com/en-us/azure/architecture/patterns/?utm_source=chatgpt.com).

## **4. Cloud-native Applications**

Cloud-native is an architectural and operational approach to building applications that take advantage of cloud infrastructure.

It is not simply an application written in Go, deployed in Docker, or hosted on Kubernetes.

Important cloud-native characteristics include:

- Containerization.
- Automated deployment.
- Horizontal scalability.
- Resilience to infrastructure failures.
- Observability.
- Automation and orchestration.
- Infrastructure as Code.
- Configuration externalization.

Two concepts from your notes deserve particular attention.

### **4.1 Observability**

Observability is the ability to understand a system's internal state by examining the outputs it produces.

The three commonly discussed pillars of observability are:

**Logs**

Records of events that occurred inside the application.

Example:

```plaintext
2026-12-29 12:30:45
level=error
service=billing
message="Failed to update customer wallet"
customer_id=123
```

**Metrics**

Numerical measurements collected over time.

Examples:

- Requests per second (RPS).
- CPU and memory utilization.
- HTTP 5xx error rate.
- Database connection pool utilization.
- Request latency.
- Queue length.

**Traces**

Records of how a request travels through multiple components and services.

For example:

```plaintext
API Gateway
    |
    v
Authentication Service
    |
    v
Geo-search Service
    |
    v
Billing Service
    |
    v
PostgreSQL
```

Distributed tracing helps identify which component contributes most to request latency.

Other important observability concepts include:

- Correlation IDs.
- Distributed trace IDs.
- Structured logging.
- OpenTelemetry.
- Alerting.
- Service-level indicators (SLIs).
- Service-level objectives (SLOs).

### **4.2 Disposable Applications**

A disposable application instance is one that can be terminated, restarted, replaced, or scaled down without losing essential application state.

For example:

Suppose you run five instances of your API behind a load balancer.

If one instance crashes, the system should be able to replace it without requiring manual intervention or losing important business data.

This implies several design considerations:

- Do not rely on local application memory for essential persistent state.
- Store important data in external databases or shared infrastructure.
- Keep application instances replaceable.
- Handle graceful shutdown.
- Implement health checks.
- Avoid relying on local files for persistent business data.

**Important:** Disposable does not mean stateless in every possible sense. It means the instance itself should not be irreplaceable or the sole owner of important persistent state.

### **4.3 Why Go Is Suitable for Cloud-native Applications**

Go is particularly suitable for many cloud-native backend services because of:

- Compiled native binaries.
- Relatively low memory overhead.
- Fast startup times.
- Built-in concurrency primitives (goroutines and channels).
- Efficient networking support.
- Straightforward deployment.
- Strong standard library.

However, Go is not inherently required for cloud-native applications. Node.js, Java, .NET, Python, and other technologies can also be used successfully.

**Recommended reading:**

- [The Twelve-Factor App](https://12factor.net/?utm_source=chatgpt.com) — Principles for building maintainable, deployable applications.
- [What is OpenTelemetry?](https://opentelemetry.io/docs/what-is-opentelemetry/?utm_source=chatgpt.com)
- [Kubernetes Pod Lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/?utm_source=chatgpt.com) — Useful for understanding disposable workloads.

## **5. Performance: Latency, Throughput, and Percentiles**

Performance is one of the most important non-functional requirements in API development.

Three concepts should be distinguished.

### **5.1 Latency**

Latency is the amount of time required to complete an operation.

For an HTTP API, request latency is generally measured from the moment the server receives a request until it finishes producing the response.

Latency can be measured at different levels:

- Application processing time.
- Database query execution time.
- Network communication time.
- End-to-end request duration.

### **5.2 Throughput**

Throughput measures how much work a system can perform within a given period.

For HTTP APIs, common measurements include:

- Requests per second (RPS).
- Transactions per second (TPS).
- Messages processed per second.

A system that handles 2,000 RPS has a throughput of 2,000 requests per second under the specified workload.

Throughput and latency are related, but increasing throughput does not necessarily mean decreasing latency.

### **5.3 Latency Percentiles: p50, p95, and p99**

Average latency alone is insufficient to evaluate API performance.

Consider a service that processes 1,000 requests:

- 500 requests take 50 ms.
- 450 requests take 100 ms.
- 50 requests take 1,000 ms.

The average latency is 95 ms, but this number hides the experience of the slowest requests.

Percentiles provide a better understanding.

| Metric | Meaning                                  |
| ------ | ---------------------------------------- |
| p50    | 50% of requests finish within this time. |
| p90    | 90% of requests finish within this time. |
| p95    | 95% of requests finish within this time. |
| p99    | 99% of requests finish within this time. |

For example:

```plaintext
p50 = 50 ms
p95 = 200 ms
p99 = 800 ms
```

This means 95% of requests finish within 200 ms, while the slowest 1% take longer than 800 ms.

These measurements are particularly useful when establishing Service Level Objectives (SLOs).

Example:

```plaintext
99% of API requests should complete within 500 ms.
```

This is a latency SLO.

**Recommended reading:**

- [Google SRE: Monitoring Systems with Advanced Analytics](https://sre.google/workbook/monitoring/?utm_source=chatgpt.com) — Understanding percentiles and why averages can be misleading.
- [Latency Numbers Every Programmer Should Know (Interactive)](https://philbogle.github.io/interactive-latency-numbers/?utm_source=chatgpt.com) — An updated interactive reference for understanding hardware and network latency.

### **5.4 Latency Numbers Every Programmer Should Know**

A useful exercise is to understand the approximate cost of common computer operations.

The following numbers are illustrative historical estimates, not guaranteed performance characteristics of modern hardware.

| Operation                          | Approximate latency |
| ---------------------------------- | ------------------- |
| L1 cache reference                 | 0.5 ns              |
| L2 cache reference                 | 7 ns                |
| Main memory reference              | 100 ns              |
| Send 1 KB over 1 Gbps network      | 10 μs               |
| Random 4 KB SSD read               | 150 μs              |
| Same-datacenter network round trip | 500 μs              |
| SSD sequential read of 1 MB        | 1 ms                |
| Disk seek                          | 10 ms               |
| Cross-continent network round trip | 150 ms              |

The important lesson is that accessing local memory is substantially cheaper than communicating with another machine.

This explains why caching can improve performance significantly.

However, these figures depend on hardware, operating systems, network topology, storage devices, and workload characteristics.

## **6. Caching, Cache Misses, and the Thundering Herd Problem**

Caching is one of the most common techniques for improving application performance and reducing infrastructure costs.

A cache stores frequently accessed data in a faster storage layer to avoid repeatedly retrieving it from the original source.

Typical caching layers include:

1. CPU cache.
2. Application-level in-memory cache.
3. Distributed cache such as Redis.
4. Database buffer cache.
5. CDN and HTTP caching.

### **6.1 Cache Hit and Cache Miss**

**Cache hit:** Requested data exists in the cache.

**Cache miss:** Requested data does not exist in the cache, so the application must retrieve it from the original data source.

Example:

```plaintext
API Request
    |
    v
Check Redis
    |
    +---- Cache Hit ----> Return Data
    |
    +---- Cache Miss
              |
              v
         Query Database
              |
              v
         Update Cache
              |
              v
         Return Data
```

### **6.2 Cache Stampede / Thundering Herd Problem**

This is likely the problem you noted as `Thunder-...?`.

The **Thundering Herd Problem**, also commonly called a cache stampede, occurs when multiple concurrent requests attempt to retrieve the same missing or expired cache entry.

Imagine that a popular location record is cached in Redis with a TTL of 10 minutes.

After 10 minutes, the cache entry expires.

Now suppose 1,000 requests for the same location arrive almost simultaneously.

All 1,000 requests discover that the cache entry is missing and independently query PostgreSQL.

This creates unnecessary database load.

**Without request coalescing**

1,000 concurrent API requests

# **1,000**

Database queries

# **1**

Missing cache entry

**With request coalescing**

1,000 concurrent API requests

# **1**

**Database query**

Other requests wait for and reuse its result.

### **6.3 Duplicate Call Suppression / Request Coalescing**

The solution is to ensure that only one request performs the expensive operation for a particular cache key while other requests wait for its result.

This technique is known as:

- Request coalescing.
- Single-flight execution.
- Duplicate call suppression.

In Go, the `singleflight` package provides this functionality.

[Go singleflight package documentation](https://pkg.go.dev/golang.org/x/sync/singleflight?utm_source=chatgpt.com)

Conceptual implementation:

```go
var group singleflight.Group

func GetLocation(id string) (Location, error) {
    value, err, _ := group.Do(id, func() (any, error) {
        return fetchLocationFromDatabase(id)
    })

    if err != nil {
        return Location{}, err
    }

    return value.(Location), nil
}
```

The implementation ensures that concurrent requests for the same ID share one execution.

**Important:** Go's `singleflight` operates within one application process. If you have multiple application instances, each instance has its own singleflight group. A distributed locking or coordination mechanism may be needed if you require suppression across instances.

### **6.4 Other Cache Stampede Prevention Techniques**

- TTL jitter: Add random variation to expiration times to prevent many keys expiring simultaneously.
- Stale-while-revalidate: Continue serving stale data while refreshing it in the background.
- Distributed locks: Coordinate cache regeneration across multiple instances.
- Probabilistic early expiration: Refresh frequently accessed entries before they expire.

**Recommended reading:**

- [Redis: Cache Stampede](https://redis.io/blog/cache-stampede/?utm_source=chatgpt.com) — Cache stampede prevention.
- [Go singleflight documentation](https://pkg.go.dev/golang.org/x/sync/singleflight?utm_source=chatgpt.com).

# **Part 2 — Designing a Pay-as-you-go Geo-search API**

## **7. Understanding the Product and Its Requirements**

Consider a company that owns a database containing geographical information.

It wants to monetize this information by providing a Geo-search API.

Customers are primarily other companies that integrate the API into their applications.

For example:

```http
GET /api/v1/locations/search?q=hamburg
Authorization: Bearer YOUR_API_KEY
```

The service returns geographical information and charges customers according to their API usage.

Two payment models are supported:

**Prepaid**

Customers purchase credits in advance. Every billable API request deducts credits from their wallet.

**Postpaid**

Customers consume the service and receive an invoice periodically.

The architecture must support:

- Customer registration.
- API key management.
- Authentication and authorization.
- Usage tracking.
- Pricing plans.
- Billing.
- Wallet management.
- Usage limits.
- Reporting.
- Reliable data storage.
- High request throughput.

Before designing the architecture, identify the most important assumptions.

## **8. Capacity Planning**

Capacity planning means estimating the resources required to handle current and future workloads while satisfying performance and availability requirements.

It helps answer questions such as:

- How many application instances are required?
- How much CPU and RAM do we need?
- How many database connections are required?
- Can the database handle the expected read/write workload?
- Do we need Redis?
- When should we scale horizontally?
- What happens when traffic increases unexpectedly?

### **8.1 Estimate the Workload**

Your initial assumption:

```plaintext
Registered customers: 10,000
Expected throughput: 2,000 RPS
```

These numbers are a starting point, not a complete capacity plan.

We need to establish additional assumptions:

- Is 2,000 RPS the average or peak throughput?
- What is the expected growth rate?
- How many requests does each customer generate?
- What percentage of requests are billable?
- What is the read/write ratio?
- What is the average response size?
- What is the expected latency?
- How much traffic can be bursty?

For example, if 2,000 RPS is sustained continuously:

\\[ 2000 \times 60 \times 60 \times 24 =172,800,000 \\]

That means approximately 172.8 million requests per day.

If every request is billable, this is also the approximate number of daily billing events.

This immediately reveals that billing architecture is an important capacity consideration.

### **8.2 Little's Law**

An important concept in capacity planning is Little's Law:

\\[ L = \lambda W \\]

Where:

- \\(L\\) = Average number of requests in the system.
- \\(\lambda\\) = Average arrival rate (requests per second).
- \\(W\\) = Average time spent in the system (seconds).

For example:

```plaintext
Arrival rate: 2,000 RPS
Average response time: 100 ms (0.1 seconds)
```

Then:

\\[ L = 2000 \times 0.1 = 200 \\]

On average, approximately 200 requests are in progress simultaneously.

This is useful for estimating concurrency, connection requirements, and resource consumption.

### **8.3 Load Testing**

Capacity planning should not rely exclusively on theoretical calculations.

Use load-testing tools to measure actual system behavior.

Useful tools include:

- [Grafana k6](https://k6.io/docs/?utm_source=chatgpt.com)
- [Gatling](https://gatling.io/?utm_source=chatgpt.com)
- [Apache JMeter](https://jmeter.apache.org/?utm_source=chatgpt.com)

Measure:

- Maximum sustainable RPS.
- p95 and p99 latency.
- CPU and RAM utilization.
- Database connection utilization.
- Error rate.
- Queue processing throughput.

Also perform stress testing, spike testing, and soak testing.

**Recommended reading:**

- [Google SRE: Production Services Best Practices — Capacity Planning](https://sre.google/sre-book/service-best-practices/?utm_source=chatgpt.com).
- [Google SRE: Handling Overload](https://sre.google/sre-book/handling-overload/?utm_source=chatgpt.com).

## **9. Access Management**

Access management determines which customers can access the API and what they are allowed to do.

It is closely related to:

- Authentication.
- Authorization.
- API key management.
- Rate limiting.
- Quotas.
- Customer plans.
- Usage tracking.

### **9.1 Understanding the Customers**

The number and characteristics of customers affect architectural decisions.

For example:

| Customer characteristic        | Architectural implication            |
| ------------------------------ | ------------------------------------ |
| 10,000 registered customers    | Customer and credential management   |
| Different usage volumes        | Per-customer rate limiting           |
| Enterprise customers           | Custom quotas and pricing            |
| High request volume            | Efficient authentication and billing |
| Multiple API keys per customer | Key-to-customer mapping              |
| Revoked or compromised keys    | Key invalidation mechanism           |

The important point is that customer count alone does not determine capacity.

A single enterprise customer could generate more traffic than thousands of smaller customers.

### **9.2 Authentication vs. Authorization**

These concepts should be distinguished.

**Authentication:** Determines who is making a request.

**Authorization:** Determines what that authenticated customer is allowed to do.

For example:

```plaintext
Request
   |
   v
Validate API Key
   |
   v
Identify Customer
   |
   v
Check Customer Status
   |
   v
Check API Permissions
   |
   v
Check Usage Quota
   |
   v
Allow / Reject Request
```

### **9.3 API Keys**

API keys are a common authentication mechanism for machine-to-machine communication.

An API key can be generated as a cryptographically secure random string.

Example:

```plaintext
geo_live_7f8a91b2c3d4e5f6...
```

The key should have sufficient entropy to make guessing computationally infeasible.

**Encryption is not required to generate a random API key.**

However, there is an important distinction between generating and storing API keys.

A recommended approach:

1. Generate a cryptographically secure random key.
2. Display the complete key to the customer only when it is created.
3. Store a cryptographic hash of the key in the database.
4. When a request arrives, hash the supplied key and look up its corresponding record.
5. Never log the full API key.

A key prefix or public identifier can be stored alongside the hash to make key lookup more efficient.

For example:

```plaintext
API Key:
geo_live_7f8a91b2c3d4e5f6

Database:
- key_id
- customer_id
- key_prefix
- key_hash
- created_at
- expires_at
- revoked_at
```

Use a secure cryptographic hash such as SHA-256 for high-entropy randomly generated keys. Password hashing algorithms such as Argon2 are designed for low-entropy human passwords and are not necessarily appropriate for random API tokens.

### **9.4 Stateful vs. Stateless Authentication**

API key authentication can be implemented using different approaches.

**Stateful authentication**

The application consults a data store to determine whether an API key is valid.

Example:

```plaintext
API Request
    |
    v
Application
    |
    v
Redis / Database
    |
    v
Check API Key Status
    |
    v
Allow / Reject
```

The application relies on centrally maintained authentication state.

**Stateless authentication**

The application can validate a self-contained signed credential without looking up its status on every request.

A common example is a signed JWT.

However, there is an important distinction:

A random API key is not automatically a stateless credential.

A random API key still needs to be looked up somewhere to establish which customer it belongs to and whether it is valid.

A JWT can contain claims such as:

```json
{
  "sub": "customer_123",
  "permissions": ["geo:search"],
  "exp": 1798560000
}
```

The signature allows the server to verify that the token has not been modified.

### **9.5 Choosing Between Stateful and Stateless Authentication**

| Consideration         | Stateful                        | Stateless                               |
| --------------------- | ------------------------------- | --------------------------------------- |
| Immediate revocation  | Easier                          | Requires additional mechanisms          |
| Per-request lookup    | Usually required, unless cached | Not required for signature verification |
| Shared state          | Required                        | Not required for basic verification     |
| Token expiration      | Centrally controlled            | Encoded in token                        |
| Infrastructure        | Database or cache               | Cryptographic verification              |
| Authorization changes | Can take effect immediately     | May remain stale until token expires    |

**Important correction to your original note:**

Scalability does not automatically favor stateless authentication.

For example, short-lived JWTs may require frequent refresh operations, potentially creating additional load.

Likewise, a stateful design can scale very well when authentication data is efficiently cached.

The correct choice depends on revocation requirements, request volume, cache behavior, and operational complexity.

### **9.6 API Key Revocation Policies**

Your note about revocation SLA is important.

SLA here refers to the maximum acceptable time between revoking a key and preventing it from being used.

For example:

| Revocation policy                   | Maximum propagation delay                                          |
| ----------------------------------- | ------------------------------------------------------------------ |
| Immediate centralized validation    | Near-immediate, subject to propagation and in-flight requests      |
| Local cache with 30-second TTL      | Up to approximately 30 seconds                                     |
| Background polling every 60 seconds | Up to approximately 60 seconds plus processing delay               |
| Long-lived stateless token          | Until expiration, unless an additional revocation mechanism exists |

This is a business decision, not just a technical decision.

For example:

- A low-risk internal API might tolerate 60 seconds.
- A financial API might require much stricter revocation guarantees.

Also, immediate revocation does not automatically cancel requests that have already passed authentication.

## **10. API Key Storage and In-memory Caching**

Your initial proposal:

```plaintext
10,000 API keys
Database storage + application-level in-memory map
```

This is a reasonable starting point.

For example:

```go
map[string]APIKeyData
```

The map can contain:

```plaintext
Hashed API key -> {
    CustomerID,
    Permissions,
    Status,
    RateLimit,
    PlanID
}
```

### **10.1 In-memory vs. Redis**

| Consideration           | Application memory   | Redis                    |
| ----------------------- | -------------------- | ------------------------ |
| Access latency          | Very low             | Network-dependent        |
| Shared across instances | No                   | Yes                      |
| Data persistence        | No, normally         | Configurable             |
| Invalidation            | Requires propagation | Centralized data changes |
| Operational complexity  | Low                  | Higher                   |

A local map lookup can be extremely fast, often on the order of nanoseconds to tens of nanoseconds depending on implementation and hardware.

Redis access usually involves network communication and can range from sub-millisecond to several milliseconds depending on deployment topology and workload.

The exact numbers should be measured in your environment.

### **10.2 The Invalidation Problem**

Suppose your API runs on three instances:

```plaintext
                 Load Balancer
                       |
           +-----------+-----------+
           |           |           |
           v           v           v
        API-1        API-2        API-3
           |           |           |
       Local Map   Local Map   Local Map
```

A customer revokes an API key.

How do you invalidate it in all three instances?

This is a cache invalidation problem.

There are two broad approaches.

### **Option A: Real-time or Near-real-time Invalidation**

Use a centralized event mechanism to notify all application instances when an API key is revoked.

Two common approaches:

**1. Publish/Subscribe (Pub/Sub)**

The process:

1. Customer revokes an API key.
2. Application updates the key's status in PostgreSQL.
3. Application publishes an invalidation event.
4. All subscribed application instances receive the event.
5. Each instance removes the key from its local cache.

Example:

```plaintext
                  PostgreSQL
                      |
                      v
               Revoke API Key
                      |
                      v
                  Redis Pub/Sub
                 /      |      \
                v       v       v
              API-1   API-2   API-3
                |       |       |
                v       v       v
            Invalidate Local Cache
```

This is efficient and relatively straightforward.

However, Redis Pub/Sub is not a durable messaging mechanism. If an instance disconnects, it can miss events.

Therefore, you need an additional recovery mechanism, such as:

- Periodic reconciliation.
- Cache expiration.
- Clearing the local cache after reconnecting.
- Rechecking the central source of truth.

**2. Durable Event Delivery**

Instead of relying exclusively on Pub/Sub, publish invalidation events through a durable message broker.

Examples:

- RabbitMQ.
- Apache Kafka.
- Redis Streams.

The broker can retain events so disconnected consumers can catch up, depending on its configuration and delivery guarantees.

For important events, a transactional outbox is particularly useful. More on this later.

### **Option B: Periodic Background Synchronization**

This is the simpler alternative.

The process:

1. Application instances periodically query PostgreSQL or Redis for invalidation updates.
2. Each instance identifies revoked or modified keys.
3. Each instance updates its local cache.
4. The process repeats at a configured interval.

For example:

```plaintext
Synchronization interval: 30 seconds
```

An implementation can use a monotonically increasing version or update timestamp.

A more scalable approach is to maintain an `updated_at` timestamp or a change sequence.

Conceptually:

```sql
SELECT *
FROM api_keys
WHERE updated_at > $1;
```

Here `$1` represents the last synchronization timestamp.

For large datasets, proper indexing is important.

**Potential problem:** Timestamp-based polling must handle clock differences, equal timestamps, pagination, and records modified during synchronization. A monotonic change sequence or database-generated version is often more reliable.

### **10.3 Recommended Initial Approach**

For 10,000 customers, I would initially consider:

- PostgreSQL as the source of truth.
- Redis for shared authentication caching.
- Application-level in-memory caching only if measurements justify it.
- A short TTL to limit stale credentials.
- Explicit invalidation events for faster revocation.
- Periodic reconciliation as a recovery mechanism.

This avoids introducing distributed cache-coherence complexity too early.

**Recommended reading:**

- [Redis Client-side Caching and Invalidation](https://redis.io/docs/latest/develop/reference/client-side-caching/?utm_source=chatgpt.com).
- [Redis: Cache Consistency Strategies](https://redis.io/blog/cache-consistency-strategies/?utm_source=chatgpt.com).
- [OWASP REST Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html?utm_source=chatgpt.com).

# **Part 3 — Application Architecture and Domain Boundaries**

## **11. Modular Monolith vs. Microservices**

Your notes correctly suggest starting with a modular monolith.

A modular monolith is an application deployed as a single unit but internally organized into independent modules with clearly defined responsibilities.

For the Geo-search service, possible modules include:

1. User Access.
2. Wallet and Payments.
3. Billing and Pricing.
4. Geo-search.

### **11.1 Why Start with a Modular Monolith?**

Microservices introduce additional complexity:

- Network communication.
- Distributed transactions.
- Service discovery.
- Independent deployment.
- Distributed tracing.
- Inter-service authentication.
- Data consistency.
- More complicated testing and debugging.

If your system does not yet require independent scaling or deployment, these complexities may not be justified.

A modular monolith allows you to maintain clear domain boundaries without introducing distributed infrastructure.

### **11.2 What Does a Good Module Look Like?**

Each module should encapsulate its own business logic and expose a well-defined interface.

For example:

```plaintext
src/
  modules/
    user-access/
      handlers/
      services/
      repositories/
      models/

    wallet-payment/
      handlers/
      services/
      repositories/
      models/

    billing-pricing/
      handlers/
      services/
      repositories/
      models/

    geo-search/
      handlers/
      services/
      repositories/
      models/
```

The modules should not directly manipulate each other's internal implementation details.

For example, the Geo-search module should not directly update wallet tables.

Instead, it should interact with a billing interface.

Conceptually:

```go
type BillingService interface {
    Charge(ctx context.Context, input ChargeInput) error
}
```

The actual implementation can be provided by the billing module.

### **11.3 When Should You Split a Module into a Microservice?**

Possible reasons:

- Independent scaling requirements.
- Independent deployment requirements.
- Different reliability requirements.
- Different technology requirements.
- Separate team ownership.
- Strongly independent business domains.
- A need to isolate failures.

For example, if the billing module eventually becomes a high-volume financial subsystem, it might be extracted into an independent service.

However, splitting services should be a deliberate decision supported by measurable needs.

### **11.4 A Single Module vs. Multiple Modules**

Your note says:

> Start with one single module when you're not sure; extend to multiple modules if necessary.

I would refine this slightly:

Start with a simple architecture, but identify meaningful business boundaries early.

You do not need to implement complex module abstractions for every possible future feature. However, keeping authentication, billing, and Geo-search responsibilities logically separate from the beginning will make the application easier to evolve.

**Recommended reading:**

- [AWS: Domain-Driven Design and Hexagonal Architecture](https://docs.aws.amazon.com/prescriptive-guidance/latest/hexagonal-architectures/overview.html?utm_source=chatgpt.com).
- [AWS: Decomposing Monoliths by Subdomain](https://docs.aws.amazon.com/prescriptive-guidance/latest/modernization-decomposing-monoliths/decompose-subdomain.html?utm_source=chatgpt.com).
- [Martin Fowler: Microservices](https://www.martinfowler.com/articles/microservices.html?utm_source=chatgpt.com).

# **Part 4 — Billing and Consistency**

## **12. Understanding Consistency Models**

One of the most important decisions in a pay-as-you-go API is how billing data is recorded.

Suppose a customer makes an API request costing $0.001.

At 2,000 RPS, you could potentially be processing 2,000 billing events per second.

If every request requires a synchronous database write, billing could become a significant contributor to database load and API latency.

This introduces a consistency decision.

### **12.1 Strong Consistency**

In a simplified database context, strong consistency means that once a transaction commits, subsequent reads observe the committed change according to the database's consistency guarantees.

For example:

```plaintext
API Request
    |
    v
Process Geo-search
    |
    v
Update Wallet in PostgreSQL
    |
    v
Commit Transaction
    |
    v
Return Response
```

Advantages:

- Billing changes are immediately visible after commit.
- Easier to reason about wallet balances.
- Database transactions provide atomicity.
- Easier to prevent concurrent balance updates from overspending.

Disadvantages:

- Additional database writes.
- Increased request latency.
- Billing availability can affect API availability.
- High write throughput can create database pressure.

### **12.2 Eventual Consistency**

Eventual consistency means that different parts of the system may temporarily contain different versions of the data, but they are expected to converge if updates are successfully processed.

For example:

```plaintext
API Request
    |
    v
Process Geo-search
    |
    v
Record Billing Event
    |
    v
Return Response
    |
    v
Background Worker
    |
    v
Update Billing Database
```

The customer might see their usage or wallet balance updated a few seconds later.

Advantages:

- Reduced synchronous database workload.
- Lower request latency.
- Better separation between API processing and billing.
- Potentially higher throughput.

Disadvantages:

- Temporary inconsistency.
- More complicated error handling.
- Requires durable event processing.
- Duplicate processing must be prevented.
- Billing failures require recovery mechanisms.

### **12.3 What Is the Alternative to Eventual Consistency?**

The alternative is not simply another consistency model.

The architectural choice is usually between:

- Synchronous processing with transactional guarantees.
- Asynchronous processing with eventual consistency.
- A hybrid approach that combines synchronous enforcement with asynchronous accounting or reporting.

For example, you can synchronously enforce prepaid wallet limits while asynchronously aggregating usage statistics.

This is particularly useful for the Geo-search service.

## **13. Billing Execution and Business Rules**

Your note:

> Billing execution should be effective after response. Don't charge when the server responds with 5xx errors.

This is a reasonable business rule, but it needs more precise definition.

An HTTP 5xx response does not necessarily mean that the underlying operation failed.

Consider this sequence:

1. The server successfully processes a Geo-search request.
2. The billing operation succeeds.
3. The server attempts to return the response.
4. A network or application failure occurs.
5. The client receives an HTTP 500 response or a connection failure.

The business operation might have succeeded even though the client did not receive a successful response.

Therefore, billing should be based on an explicitly defined **billable event**, not simply the HTTP response status.

For example:

```plaintext
Billable event:
A successfully completed Geo-search operation
that returns a valid result according to the service's
billing policy.
```

You must also define:

- Are empty search results billable?
- Are invalid requests billable?
- Are rate-limited requests billable?
- Are internal server errors billable?
- Are client cancellations billable?
- What happens if a customer retries a request?

### **13.1 Idempotency**

Idempotency is essential in billing systems.

An operation is idempotent if repeating it produces the same intended effect as executing it once.

Suppose the client sends a request:

```http
POST /api/v1/geo-search
Idempotency-Key: request-123
```

The server processes the request, but the client never receives the response.

The client retries with the same idempotency key.

The server should recognize that the operation has already been processed and avoid charging the customer twice.

A database table might look like this:

```plaintext
billing_events
--------------
id
customer_id
idempotency_key
request_id
amount
status
created_at
```

Add a unique constraint to the appropriate idempotency scope, such as:

```sql
UNIQUE (customer_id, idempotency_key)
```

The exact design depends on whether one idempotency key represents an entire API operation, a billing event, or a particular customer action.

**Recommended reading:**

\- [Stripe: Idempotent Requests](https://stripe.com/docs/api/idempotent_requests?utm_source=chatgpt.com).

## **14. Redis as a High-throughput Billing Buffer**

Your original proposal:

> Redis (write-heavy): Send billing to Redis with each request using a Lua script for atomic updates, then periodically batch the data into PostgreSQL using background workers.

This is a possible architecture, but it requires some important qualifications.

### **14.1 Why Use Redis Lua Scripts?**

Redis supports Lua scripts that execute atomically.

This means Redis executes the script without interleaving other commands during its execution.

This is useful when multiple operations must be performed together.

For example:

```lua
local balance = tonumber(redis.call("GET", KEYS[1]) or "0")
local amount = tonumber(ARGV[1])

if balance < amount then
    return 0
end

balance = balance - amount

redis.call("SET", KEYS[1], balance)

return 1
```

This example illustrates atomic balance deduction.

It is not a complete production wallet implementation, but it demonstrates the concept.

Official documentation:

[Redis: Scripting with Lua](https://redis.io/docs/latest/interact/programmability/eval-intro/?utm_source=chatgpt.com).

### **14.2 The Important Problem: Redis-to-PostgreSQL Data Loss**

Suppose your application records billing events in Redis.

A background worker is responsible for transferring these events into PostgreSQL.

Now imagine:

1. A customer makes 10,000 requests.
2. Billing events are stored in Redis.
3. The background worker has not processed all events.
4. Redis crashes or experiences a failure.
5. Some billing events are lost.

The result is incorrect customer billing.

This is a serious problem for a financial subsystem.

Redis persistence options, replication, and high availability can reduce risk, but they should not automatically be treated as equivalent to a durable financial ledger.

### **14.3 A Better Approach: Durable Messaging**

For important billing events, consider using a durable message broker or a transactional database-backed event mechanism.

Possible technologies:

- RabbitMQ.
- Apache Kafka.
- Redis Streams.
- PostgreSQL transactional outbox.

For example:

```plaintext
             Geo-search API
                   |
                   v
             Billing Event
                   |
                   v
          Durable Event Storage
                   |
                   v
             Billing Worker
                   |
                   v
              PostgreSQL
                   |
                   v
           Customer Ledger
```

A durable queue should support appropriate message persistence, acknowledgments, redelivery, and monitoring.

Even then, consumers should be idempotent because messages can be delivered more than once.

### **14.4 The Transactional Outbox Pattern**

The transactional outbox pattern is especially useful when you need to update a database and publish an event reliably.

Suppose your application needs to:

1. Save a billing event.
2. Publish the event to a message broker.

If the database write succeeds but message publication fails, your system becomes inconsistent.

The outbox pattern solves this by writing both the business record and an outbox record within the same database transaction.

Example:

```plaintext
Database Transaction
    |
    +---- Insert Billing Event
    |
    +---- Insert Outbox Event
    |
    v
Commit Transaction
```

A background publisher subsequently reads the outbox table and publishes its events.

After successful publication, it marks them as processed.

```plaintext
PostgreSQL
    |
    v
Outbox Table
    |
    v
Background Publisher
    |
    v
Message Broker
    |
    v
Billing Consumer
```

This prevents the common dual-write problem.

The consumer must still handle duplicate messages safely.

**Recommended reading:**

- [AWS: Transactional Outbox Pattern](https://docs.aws.amazon.com/en_en/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html?trk=article-ssr-frontend-pulse_little-text-block&utm_source=chatgpt.com).
- [Redis Transactions](https://redis.io/docs/latest/manual/transactions/?utm_source=chatgpt.com).
- [RabbitMQ: Work Queues (Go)](https://www.rabbitmq.com/tutorials/tutorial-two-go?utm_source=chatgpt.com).

### **14.5 Recommended Billing Strategy**

For this particular product, I would separate billing into two responsibilities:

**A. Financial correctness**

The system must never silently lose billable events or charge a customer twice.

Use:

- Durable billing records.
- Unique event IDs.
- Idempotent consumers.
- Transactional database updates.
- Reconciliation jobs.

**B. High-throughput usage aggregation**

Usage reports, analytics, dashboards, and some invoice calculations can be processed asynchronously.

For example:

```plaintext
Billable API Operation
        |
        v
Durable Billing Event
        |
        +----------------------+
        |                      |
        v                      v
Financial Ledger       Usage Aggregation
        |                      |
        v                      v
PostgreSQL             Batch Processing
                               |
                               v
                         Analytics Tables
```

This separates financial correctness from analytics performance.

## **15. Prepaid Wallet Architecture**

Prepaid billing introduces an additional requirement: the system must prevent customers from consuming more credits than they have available.

Imagine a customer has $10 in their wallet.

Two requests arrive simultaneously, each costing $7.

A naïve implementation could perform:

```plaintext
Request A reads balance = $10
Request B reads balance = $10

Request A deducts $7
Request B deducts $7
```

The customer would end up with a negative balance.

This is a race condition.

### **15.1 Atomic Balance Updates**

Use a database transaction or an atomic conditional update.

For PostgreSQL:

```sql
UPDATE wallets
SET balance = balance - $7
WHERE customer_id = $123
  AND balance >= $7
RETURNING balance;
```

If the query returns a row, the deduction succeeded.

If it returns no row, the customer did not have sufficient funds.

The database performs the conditional update atomically.

You can also use row-level locking within a transaction for more complicated wallet operations.

### **15.2 Ledger-based Accounting**

For financial systems, maintaining a transaction ledger is generally preferable to treating the current wallet balance as the only financial record.

Example:

```plaintext
wallet_transactions
-------------------
id
customer_id
transaction_type
amount
reference_id
created_at
```

Possible transaction types:

- Deposit.
- API usage charge.
- Refund.
- Manual adjustment.
- Payment reversal.

The ledger provides an auditable history.

A wallet balance can be maintained as a cached or materialized current balance, updated transactionally alongside ledger entries.

For example:

```plaintext
Initial deposit:      +100.00
Geo-search charge:      -0.01
Geo-search charge:      -0.01
Refund:                 +5.00
--------------------------------
Current balance:      104.98
```

For enterprise-grade financial accounting, consider double-entry bookkeeping, in which every financial transaction produces balanced debit and credit entries.

### **15.3 A Hybrid Wallet Strategy**

A practical architecture might look like this:

- PostgreSQL maintains the authoritative financial ledger.
- PostgreSQL transactions enforce wallet balance constraints.
- Redis caches non-authoritative wallet information for display.
- Durable billing events feed usage aggregation.
- Background workers handle reporting and reconciliation.

Do not rely exclusively on an eventually consistent Redis balance to authorize prepaid requests unless you have explicitly designed and accepted the overspending risk.

# **Part 5 — Pricing and Commercial Considerations**

## **16. Pricing Plans**

Your note:

> Separate plans for small/enterprise companies.

This is a good starting point, but pricing should be designed as part of the API's domain model rather than treated as a simple configuration variable.

Possible pricing models:

### **16.1 Pay-per-request**

Customers pay for each successful billable request.

Example:

```plaintext
Geo-search API:
$0.001 per request
```

### **16.2 Subscription with Included Usage**

Customers pay a fixed monthly fee that includes a certain number of requests.

Example:

| Plan         | Monthly fee | Included requests |
| ------------ | ----------- | ----------------- |
| Starter      | $10         | 10,000            |
| Professional | $50         | 100,000           |
| Enterprise   | Custom      | Custom            |

Additional requests can be billed separately.

### **16.3 Tiered Pricing**

The price per request decreases as usage increases.

Example:

| Monthly usage     | Price per request |
| ----------------- | ----------------- |
| 0–10,000          | $0.0010           |
| 10,001–100,000    | $0.0008           |
| 100,001–1,000,000 | $0.0005           |

### **16.4 Enterprise Pricing**

Enterprise customers might have:

- Custom pricing.
- Higher rate limits.
- Dedicated support.
- Higher availability guarantees.
- Custom billing cycles.
- Contractual SLAs.
- Dedicated infrastructure, if justified.

### **16.5 Important Pricing Architecture Considerations**

Avoid hardcoding prices into API handlers.

Instead, model pricing as configurable data.

For example:

```plaintext
pricing_plans
-------------
id
name
billing_model
currency
monthly_fee
created_at

pricing_rules
-------------
id
plan_id
operation
unit_price
minimum_quantity
maximum_quantity
effective_from
effective_until
```

A billing event should ideally retain the price that was applied when it was generated.

Why?

Suppose a customer makes a request today at $0.001 per request.

Tomorrow, you change the price to $0.002.

You must not accidentally recalculate yesterday's billing events using tomorrow's price.

Store the applied unit price and calculated amount with the billing event.

This is particularly important for historical billing, invoices, and auditing.

### **16.6 Rate Limiting vs. Billing Quotas**

These concepts are related but different.

**Rate limiting** controls how frequently a customer can make requests.

Example:

```plaintext
Maximum 100 requests per second.
```

**Billing quota** controls how much usage a customer is entitled to consume.

Example:

```plaintext
Maximum 100,000 requests per month.
```

A customer might have sufficient prepaid balance but exceed their rate limit.

Conversely, a customer might stay within the rate limit but exhaust their monthly quota.

Both mechanisms should be implemented independently.

Useful reading:

- [Redis: Rate Limiting](https://redis.io/learn/howtos/ratelimiting?utm_source=chatgpt.com).
- [Google Cloud: Rate Limiting Strategies and Techniques](https://cloud.google.com/architecture/rate-limiting-strategies-techniques?utm_source=chatgpt.com).

# **Part 6 — Additional Architectural Decisions**

The following subjects were not explicitly included in your original notes, but they are important when designing a production API service.

## **17. API Rate Limiting**

An API monetization platform should protect itself against excessive usage, whether intentional or accidental.

Rate limiting controls how many requests a customer can make within a particular time window.

Common algorithms include:

| Algorithm              | Description                                             |
| ---------------------- | ------------------------------------------------------- |
| Fixed Window Counter   | Counts requests within fixed time intervals.            |
| Sliding Window Log     | Tracks individual request timestamps.                   |
| Sliding Window Counter | Approximates a sliding window using counters.           |
| Token Bucket           | Requests consume tokens that are replenished over time. |
| Leaky Bucket           | Processes requests at a controlled rate.                |

The Token Bucket algorithm is particularly useful for APIs because it allows controlled bursts while maintaining an average request rate.

Example:

```plaintext
Maximum rate: 100 requests/second
Bucket capacity: 200 tokens

A customer can:
- Make 100 requests every second on average.
- Temporarily burst up to 200 requests.
```

Rate limiting can be implemented:

- At an API gateway.
- Inside application middleware.
- Using Redis.
- Using a dedicated rate-limiting service.

For a distributed application, the rate-limit state needs to be coordinated across instances if the limit is intended to apply globally per customer.

For example, if you have four API instances and each independently allows 100 RPS, the customer might effectively receive a limit of 400 RPS.

This is why a centralized or coordinated rate-limiting mechanism matters.

## **18. Retries, Timeouts, and Circuit Breakers**

These are fundamental resilience patterns.

### **18.1 Timeouts**

Never allow external network calls to wait indefinitely.

For example:

```plaintext
Geo-search API
    |
    v
External Geolocation Provider
    |
    v
Timeout after 2 seconds
```

If the external provider does not respond within the configured timeout, the application should stop waiting and handle the failure.

Timeouts should be chosen based on latency requirements and the dependency's expected behavior.

### **18.2 Retries**

A retry attempts an operation again after a failure.

However, not every failure should be retried.

Examples:

| Failure                          | Retry?                           |
| -------------------------------- | -------------------------------- |
| Temporary network failure        | Usually                          |
| HTTP 503                         | Often                            |
| HTTP 400                         | No                               |
| Authentication failure           | No                               |
| Database connection interruption | Depending on operation           |
| Payment timeout                  | Only with idempotency protection |

Use exponential backoff and jitter to prevent synchronized retry storms.

For example:

```plaintext
First retry:  100 ms
Second retry: 200 ms
Third retry:  400 ms
Fourth retry: 800 ms
```

The actual implementation should also impose a maximum delay and retry budget.

### **18.3 Circuit Breaker**

A circuit breaker prevents an application from repeatedly calling a dependency that is currently failing.

It commonly has three states:

- Closed: Requests are allowed.
- Open: Requests are rejected or short-circuited.
- Half-open: A limited number of test requests are allowed.

Example:

```plaintext
API
 |
 v
Payment Provider
 |
 +---- Healthy ----> Continue requests
 |
 +---- Repeated failures
              |
              v
         Circuit Opens
              |
              v
       Temporarily Stop Calls
              |
              v
         Half-open Test
              |
        +-----+-----+
        |           |
      Success     Failure
        |           |
        v           v
      Closed       Open
```

**Recommended reading:**

- [Microsoft: Circuit Breaker Pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/circuit-breaker?utm_source=chatgpt.com).
- [Microsoft: Transient Fault Handling](https://learn.microsoft.com/en-us/azure/architecture/best-practices/transient-faults?utm_source=chatgpt.com).

## **19. Database Design and Transaction Management**

For this product, PostgreSQL is a reasonable primary database.

Potential tables:

```plaintext
customers
api_keys
pricing_plans
pricing_rules
wallets
wallet_transactions
billing_events
invoices
subscriptions
outbox_events
```

Some important database considerations:

### **Indexing**

Frequently queried columns should be indexed appropriately.

Examples:

```sql
CREATE INDEX idx_api_keys_prefix
ON api_keys (key_prefix);

CREATE INDEX idx_billing_events_customer_created
ON billing_events (customer_id, created_at);
```

Avoid indiscriminately indexing every column because indexes increase storage requirements and write costs.

### **Transactions**

Use database transactions when multiple related operations must succeed or fail together.

Example:

```plaintext
BEGIN

1. Insert billing event.
2. Deduct wallet balance.
3. Insert wallet transaction.

COMMIT
```

If one operation fails, roll back the transaction.

### **Isolation Levels**

Understand the different transaction isolation levels:

- Read Uncommitted.
- Read Committed.
- Repeatable Read.
- Serializable.

PostgreSQL treats Read Uncommitted as Read Committed.

Higher isolation levels provide stronger guarantees but can introduce additional contention or transaction retries.

**Recommended reading:**

- [PostgreSQL: Transactions Tutorial](https://www.postgresql.org/docs/current/tutorial-transactions.html?utm_source=chatgpt.com).
- [PostgreSQL: Transaction Isolation](https://www.postgresql.org/docs/current/sql-set-transaction.html?utm_source=chatgpt.com).

## **20. Horizontal vs. Vertical Scaling**

Another fundamental architectural decision is how to increase system capacity.

**Vertical scaling (scale up)** means increasing the resources of an existing machine.

For example:

```plaintext
2 CPU / 4 GB RAM
        |
        v
8 CPU / 32 GB RAM
```

**Horizontal scaling (scale out)** means adding more machines or application instances.

```plaintext
       Load Balancer
             |
       +-----+-----+
       |     |     |
       v     v     v
     API-1 API-2 API-3
```

Horizontal scaling is particularly useful for stateless application instances.

However, it introduces additional considerations:

- Shared session storage.
- Distributed caching.
- Database connection management.
- Load balancing.
- Distributed locking.
- Event delivery.
- Consistency.

A horizontally scalable application can still be constrained by a single PostgreSQL database or Redis instance.

Therefore, scaling should consider the entire system rather than just the application layer.

## **21. Backpressure and Overload Protection**

What happens if the API receives 10,000 RPS while its sustainable capacity is only 2,000 RPS?

Without overload protection, the system may experience:

- Increased latency.
- Memory exhaustion.
- Database connection exhaustion.
- Growing queues.
- Request timeouts.
- Cascading failures.

Backpressure is the mechanism through which a system limits incoming work according to its ability to process it.

Possible strategies:

- Request rate limiting.
- Bounded queues.
- Concurrency limits.
- Load shedding.
- Request prioritization.
- Admission control.

For example, you might reserve processing capacity for enterprise customers rather than allowing a single customer to consume all available resources.

**Recommended reading:**

\- [Google SRE: Handling Overload](https://sre.google/sre-book/handling-overload/?utm_source=chatgpt.com).

# **Part 7 — Putting the Architecture Together**

## **22. Proposed Initial Architecture**

Based on the requirements discussed, the following is a reasonable starting architecture.

## **Geo-search API — Initial Architecture**

**API Consumers**

Small businesses and enterprise customers

**Load Balancer / API Gateway**

TLS, routing, request limits, basic protection

**Geo-search API — Modular Monolith**

**User Access**

API keys, authentication, authorization

**Geo-search**

Location queries and results

**Wallet / Payments**

Credits, deposits, transactions

**Billing / Pricing**

Usage events and pricing rules

**PostgreSQL**

Source of truth, customer data, wallets, ledger, billing events

**Redis**

Authentication cache, rate limits, temporary data

**Background Workers / Durable Messaging**

Outbox publishing, billing aggregation, reconciliation, reporting

**Observability**

Centralized logs, metrics, distributed tracing, alerts, dashboards

### **22.1 Responsibilities of Each Component**

| Component           | Responsibility                               |
| ------------------- | -------------------------------------------- |
| Load balancer       | Distribute incoming requests                 |
| API Gateway         | Routing, rate limiting, TLS termination      |
| User Access         | Authenticate and authorize customers         |
| Geo-search          | Process location queries                     |
| Wallet              | Manage customer balances and transactions    |
| Billing             | Calculate charges and record billable events |
| Pricing             | Determine applicable prices                  |
| PostgreSQL          | Persistent and authoritative business data   |
| Redis               | Low-latency shared cache and temporary state |
| Background workers  | Asynchronous processing                      |
| Message broker      | Durable event delivery, if required          |
| Observability stack | Monitoring and troubleshooting               |

This architecture does not require every component to be deployed independently.

Initially, the four business modules can run inside one Go application.

# **Part 8 — A Practical System Design Decision Checklist**

When designing a new software product, it is useful to follow a repeatable process rather than immediately selecting technologies.

Here is a suggested workflow.

## **23. System Design Workflow**

1. **Understand the product and business requirements**
   - What problem does the product solve?
   - Who are its customers?
   - What are the primary use cases?
   - What are the business rules?
   - How does the product generate revenue?
2. **Identify functional and non-functional requirements**
   - Scalability.
   - Availability.
   - Reliability.
   - Performance.
   - Security.
   - Consistency.
   - Maintainability.
3. **Estimate workload and capacity**
   - Number of customers.
   - Average and peak RPS.
   - Expected growth.
   - Read/write ratio.
   - Concurrent requests.
   - Data storage requirements.
4. **Identify business domains and boundaries**
   - Define modules.
   - Identify domain responsibilities.
   - Establish module interfaces.
   - Consider a modular monolith initially.
5. **Design data storage**
   - SQL vs. NoSQL.
   - Database schema.
   - Indexing.
   - Transaction requirements.
   - Consistency requirements.
   - Data retention.
6. **Design communication mechanisms**
   - Synchronous vs. asynchronous communication.
   - REST, gRPC, or messaging.
   - Message brokers.
   - Event-driven architecture.
   - Retry and timeout policies.
7. **Design caching and performance optimizations**
   - What should be cached?
   - Where should it be cached?
   - What is the invalidation strategy?
   - How should cache misses be handled?
   - Are there cache stampede risks?
8. **Design security and access management**
   - Authentication.
   - Authorization.
   - API keys.
   - Credential rotation and revocation.
   - Rate limiting.
   - Encryption.
9. **Design reliability mechanisms**
   - Timeouts.
   - Retries.
   - Circuit breakers.
   - Idempotency.
   - Backpressure.
   - Redundancy.
   - Disaster recovery.
10. **Design observability and operations**
    - Logging.
    - Metrics.
    - Distributed tracing.
    - Alerting.
    - Health checks.
    - Deployment and rollback.
11. **Validate architectural decisions**
    - Load testing.
    - Stress testing.
    - Failure testing.
    - Security testing.
    - Cost estimation.
    - Capacity forecasting.

## **24. Architectural Decision Records (ADRs)**

One additional practice I strongly recommend is documenting important architectural decisions.

An Architectural Decision Record (ADR) is a short document explaining:

- The problem or context.
- The decision.
- The alternatives considered.
- The reasons behind the decision.
- The consequences and trade-offs.

For example:

**ADR-001: API Key Storage**

Accepted

**Context**

The Geo-search API needs to authenticate approximately 10,000 customers and support multiple application instances.

**Decision**

Store API key hashes in PostgreSQL and use Redis for shared authentication caching.

**Alternatives considered**

- PostgreSQL lookup on every request.
- Application-level in-memory caching.
- Redis-only storage.

**Consequences**

- Reduced database lookup frequency.
- Shared authentication state across instances.
- Additional Redis infrastructure.
- Cache invalidation and TTL management required.

ADRs are particularly useful when a system evolves and developers need to understand why a particular technology or architectural pattern was selected.

**Recommended reading:**

- [Architectural Decision Records (ADR)](https://adr.github.io/?utm_source=chatgpt.com)
- [Documenting Architecture Decisions — Michael Nygard](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions?utm_source=chatgpt.com).

# **Part 9 — Recommended Learning Resources**

I would not recommend trying to learn every topic in these notes simultaneously. Some subjects are substantially larger than others.

Here is a curated reading list, organized by learning area.

## **25. System Design Fundamentals**

[Designing Data-Intensive Applications (English, Martin Kleppmann, 2017) - Galaxus](https://images.openai.com/static-rsc-4/N-VE5_Bhk3Ihc9Lz2W2sCSoBbQqZL3ZgG401VBbqIUqNFDYiKdRwUin92C73Gry6v7bQz6tMhkviyb_pKSn1_LRLYLOrf3Y03bNdfkHKUutFvWY4vBdulPSC0S-1yFE4zDhLcGULjg5QE-KJKF87D3uChuVzIr7XjSHwX6auf98?purpose=inline)

**Designing Data-Intensive Applications**

Martin Kleppmann.

Highly recommended

Databases, distributed systems, replication, partitioning, consistency, transactions, and stream processing.

[Book website](https://dataintensive.net/?utm_source=chatgpt.com)

[I’ve Read 20+ Books on System Design Interviews — Here Are My Top 5 Recommendations for 2026 | by javinpaul | Javarevisited | Medium](https://images.openai.com/static-rsc-4/LfMOe1U1_jpKOkItC86xEz6Tss82ZrnweVXnxG2C6ZJizg41dpSVUoQGzq1iW-JAYukpeENHpW25excyyeaOp_Mdt98p9fCV-yVPh9AE4mTBnf-WlY6OKMpttU7IJd5j-rirGv1cm7iMz83OJyepnKWtlcGG1mfWOkycOYYTs0Y?purpose=inline)

**System Design Interview**

Alex Xu.

Practical system design exercises covering scalability, caching, databases, distributed systems, and architectural trade-offs.

[ByteByteGo learning resources](https://www.bytebytego.com/?utm_source=chatgpt.com)

[Fundamentals of Software Architecture, 2nd Edition by Mark Richards, Paperback, 9781098175511 | Buy online at The Nile](https://images.openai.com/static-rsc-4/29j6h9W1wEqG5cYRVb3m6CG9m4gukpvbJ1rkuEc0vx8W-hOxMt7iPhw5G3SzZylT1qD8xW1ZrYie9KJA7Z5pkmQy6E7zvhcwI6HE0oEawRT78yD2gAZSZKkRnbamLqYEqLFlZHU21h5c_Ey-Hdw7jK5TPts2S4MXLeeNmXtfe4c?purpose=inline)

**Fundamentals of Software Architecture**

Mark Richards and Neal Ford.

Architectural styles, characteristics, coupling, cohesion, modularity, and architectural decision-making.

[Book website](https://www.fundamentalsofsoftwarearchitecture.com/?utm_source=chatgpt.com)

## **26. Distributed Systems and Reliability**

| Resource                                                                                                                   | What to learn                                        |
| -------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| [Distributed Systems — Maarten van Steen](https://www.distributed-systems.net/index.php/books/ds4/?utm_source=chatgpt.com) | Distributed computing fundamentals                   |
| [Google SRE Book](https://sre.google/sre-book/table-of-contents/?utm_source=chatgpt.com)                                   | Reliability, SLOs, capacity planning, and operations |
| [The Twelve-Factor App](https://12factor.net/?utm_source=chatgpt.com)                                                      | Cloud-native application principles                  |
| [OpenTelemetry Documentation](https://opentelemetry.io/docs/?utm_source=chatgpt.com)                                       | Observability and distributed tracing                |
| [Azure Architecture Patterns](https://learn.microsoft.com/en-us/azure/architecture/patterns/?utm_source=chatgpt.com)       | Practical distributed system patterns                |

## **27. Databases and Caching**

| Resource                                                                                    | What to learn                                     |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------- |
| [PostgreSQL Documentation](https://www.postgresql.org/docs/current/?utm_source=chatgpt.com) | Transactions, indexing, isolation, query planning |
| [Redis Documentation](https://redis.io/docs/latest/?utm_source=chatgpt.com)                 | Caching, data structures, Lua, Pub/Sub            |
| [Redis University and Learning Resources](https://redis.io/learn/?utm_source=chatgpt.com)   | Practical Redis applications                      |
| [Use The Index, Luke!](https://use-the-index-luke.com/?utm_source=chatgpt.com)              | Database indexing and query optimization          |

## **28. Architecture Patterns**

| Pattern                   | Recommended resource                                                                                                                                                                                               |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Modular monolith          | [Modular Monolith Primer](https://www.kamilgrzybek.com/blog/posts/modular-monolith-primer?utm_source=chatgpt.com)                                                                                                  |
| Domain-driven design      | [Martin Fowler: Domain-Driven Design](https://martinfowler.com/bliki/DomainDrivenDesign.html?utm_source=chatgpt.com)                                                                                               |
| Transactional outbox      | [AWS Transactional Outbox](https://docs.aws.amazon.com/en_en/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html?trk=article-ssr-frontend-pulse_little-text-block&utm_source=chatgpt.com) |
| Circuit breaker           | [Microsoft Circuit Breaker](https://learn.microsoft.com/en-us/azure/architecture/patterns/circuit-breaker?utm_source=chatgpt.com)                                                                                  |
| Event-driven architecture | [Microsoft Event-driven Architecture](https://learn.microsoft.com/en-us/azure/architecture/guide/architecture-styles/event-driven?utm_source=chatgpt.com)                                                          |
| CQRS                      | [Martin Fowler: CQRS](https://martinfowler.com/bliki/CQRS.html?utm_source=chatgpt.com)                                                                                                                             |

# **Part 10 — Important Corrections and Takeaways from Your Original Notes**

I want to highlight a few points where your original notes contained assumptions that need refinement.

| Original note                                                    | More accurate interpretation                                                                                                     |
| ---------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Reliability means fault tolerance.                               | Fault tolerance is one way of achieving reliability.                                                                             |
| Go is suitable for cloud-native applications.                    | Correct, but cloud-native is an architectural approach, not a programming language choice.                                       |
| In-memory access is nanoseconds and Redis is 2–3 ms.             | These are not fixed values. Benchmark actual deployments and network topologies.                                                 |
| Stateless authentication is more scalable.                       | Not necessarily. Stateless tokens can introduce revocation and refresh complications.                                            |
| API keys are random strings, no encryption needed.               | Correct for generation, but store a hash of the high-entropy key rather than plaintext.                                          |
| Redis Pub/Sub can invalidate all local caches.                   | Yes, but Pub/Sub is not durable; missed events require reconciliation.                                                           |
| Eventual consistency is suitable for high RPS.                   | It can improve throughput, but durability and financial correctness must still be guaranteed.                                    |
| Billing should happen after the HTTP response.                   | Define a successful billable business event; HTTP status alone cannot reliably establish whether processing succeeded.           |
| Redis can collect billing events and batch them into PostgreSQL. | Possible, but Redis-only buffering introduces data-loss risks. Use durable storage and recovery mechanisms for financial events. |
| Start with a single module.                                      | Start simple, but establish meaningful domain boundaries early.                                                                  |
| Separate small-business and enterprise pricing.                  | Also consider quotas, rate limits, tiered pricing, historical price snapshots, and custom SLAs.                                  |

## **My suggested learning priorities**

Considering the breadth of your notes, I would prioritize these subjects:

Priority 1

**Distributed systems fundamentals**

Understand network failures, partial failures, retries, idempotency, consistency, and transactions.

This knowledge explains why many architectural patterns exist in the first place.

Priority 2

**Database architecture and data consistency**

Understand indexing, transaction isolation, atomic updates, concurrency control, database locking, and durable storage.

Priority 3

**Caching and performance engineering**

Learn cache invalidation, cache stampedes, request coalescing, rate limiting, latency percentiles, and capacity planning.

Priority 4

**Software architecture and domain modeling**

Learn modular monoliths, DDD, bounded contexts, hexagonal architecture, and microservice decomposition.

Priority 5

**Cloud-native operations**

Learn observability, deployment strategies, container orchestration, infrastructure automation, and disaster recovery.

**My strongest recommendation:** Start with _Designing Data-Intensive Applications_ and the Google SRE Book. Together, they provide an excellent foundation for understanding the reasoning behind most of the architectural decisions in your course.

Do not approach system design as memorizing patterns such as Redis, Kafka, microservices, or CQRS. Instead, learn to recognize the underlying problem each pattern solves, the assumptions it makes, and the new problems it introduces. That is what turns architectural knowledge into engineering judgment.

# **Backend Development: Distributed Systems, Service Communication & Reliability**

These subjects are closely related. Rather than treating them as isolated backend concepts, I recommend learning them as parts of a larger subject: **designing reliable distributed backend systems**.

A backend application can start as a single Go application communicating with PostgreSQL. As it grows, it might introduce multiple services, background workers, message brokers, external APIs, WebSockets, and other infrastructure.

At that point, several new problems emerge:

- What happens if a client sends the same request multiple times?
- What happens if a service is temporarily unavailable?
- How do we communicate between services?
- How do we prevent one failing service from bringing down the entire system?
- How do we reliably process background tasks?
- How do we understand what happened when a request passes through five different services?

These are the problems we'll address.

I'll use Go examples where implementation details matter, particularly with HTTP services, PostgreSQL, and background workers.

## **Recommended learning structure**

I've reorganized your list into seven sections. The order is intentional: understand communication first, then messaging and event-driven architectures, and finally reliability and observability.

| #   | Subject                                  | Main objective                                                  |
| --- | ---------------------------------------- | --------------------------------------------------------------- |
| 1   | Idempotency                              | Safely handle duplicate requests and operations                 |
| 2   | Service communication                    | Understand synchronous and asynchronous communication protocols |
| 3   | Message queues and pub/sub               | Understand reliable message delivery and background processing  |
| 4   | Event-driven architecture                | Design systems around events and understand WebSockets          |
| 5   | Timeouts, retries and circuit breakers   | Make distributed communication resilient                        |
| 6   | Error handling and connection management | Handle failures across service boundaries                       |
| 7   | Logging and distributed tracing          | Observe, debug and understand distributed systems               |

# **1. Idempotency**

## **1.1. What is idempotency?**

An operation is idempotent if performing it multiple times produces the same intended result as performing it once.

Mathematically:

\\[ f(f(x)) = f(x) \\]

Consider an API endpoint:

```http
PUT /users/123
Content-Type: application/json

{
  "name": "John"
}
```

Executing this request ten times produces the same final state as executing it once: user 123 has the name John.

This operation is idempotent.

Now consider:

```http
POST /accounts/123/deposit

{
  "amount": 100
}
```

If the client sends this request ten times, the account might receive 1,000 instead of 100.

This operation is not naturally idempotent.

**The important distinction:** Idempotency concerns the effect of an operation, not necessarily whether the HTTP response is identical every time.

For example, the first request might return `201 Created`, while a repeated request returns the previously stored response.

## **1.2. Why is idempotency important?**

Distributed systems cannot always determine whether an operation succeeded.

Imagine this scenario:

1. A user requests a payment of $100.
2. Your Go API sends the payment request to a payment provider.
3. The provider processes the payment.
4. The provider sends a successful response.
5. Your API receives the response, but the connection to the client has already timed out.
6. The client assumes the payment failed and retries.

Your application now has a potentially dangerous situation: the payment might be processed twice.

This is called an **ambiguous outcome**.

Your application cannot safely assume that a timeout means the operation failed.

Idempotency is one of the most important mechanisms for dealing with this problem.

## **1.3. Idempotency keys**

A common solution is to let clients supply an idempotency key.

Example:

```http
POST /payments
Idempotency-Key: 8c3f1c1d-4c2a-4a7b-9d1f-123456789abc
Content-Type: application/json

{
  "account_id": 123,
  "amount": 100,
  "currency": "USD"
}
```

The client generates a unique key for each logical operation.

If it needs to retry the same payment, it must reuse the same key.

Your server then follows this logic:

1. Receive the request and its idempotency key.
2. Check whether the key has already been used.
3. If it has been completed, return the previously stored result.
4. If it is currently being processed, do not execute it again.
5. If it is new, register it and process the operation.
6. Save the result for subsequent requests.

The key identifies the logical operation, not an individual HTTP request.

### **1.4. Database architecture**

For a PostgreSQL-backed application, you can maintain an idempotency table.

Example:

```sql
CREATE TABLE idempotency_keys (
    id BIGSERIAL PRIMARY KEY,
    key VARCHAR(255) NOT NULL,
    user_id BIGINT NOT NULL,
    request_hash VARCHAR(64) NOT NULL,
    status VARCHAR(20) NOT NULL,
    response_status INTEGER,
    response_body JSONB,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    expires_at TIMESTAMPTZ NOT NULL,

    UNIQUE (user_id, key)
);
```

Some important fields:

- `key`: The client's idempotency key.
- `user_id`: Prevents different users from sharing the same idempotency namespace.
- `request_hash`: Identifies the original request payload.
- `status`: For example, `processing`, `completed`, or `failed`.
- `response_status`: Original HTTP status code.
- `response_body`: Previously generated response.
- `expires_at`: Determines when the key can be removed.

Why do we need `request_hash`?

Suppose a client sends:

```json
{
  "amount": 100
}
```

Then retries using the same key but sends:

```json
{
  "amount": 500
}
```

You should reject this request rather than silently returning or executing an operation with different parameters.

### **1.5. Implementing idempotency in Go**

A simplified architecture:

```plaintext
HTTP Handler
    |
    v
Idempotency Middleware / Service
    |
    v
PostgreSQL
    |
    v
Business Logic
    |
    v
Save Result
    |
    v
Return Response
```

I recommend implementing idempotency in a service layer rather than putting all the logic inside HTTP middleware.

Why?

Because idempotency is fundamentally a business operation concern. You may eventually want to reuse it in background jobs or internal service calls that don't involve HTTP.

A simplified Go interface:

```go
type IdempotencyRepository interface {
    Get(
        ctx context.Context,
        userID int64,
        key string,
    ) (*IdempotencyRecord, error)

    Create(
        ctx context.Context,
        record *IdempotencyRecord,
    ) error

    Complete(
        ctx context.Context,
        key string,
        statusCode int,
        response []byte,
    ) error
}
```

A simplified record:

```go
type IdempotencyRecord struct {
    UserID      int64
    Key         string
    RequestHash string
    Status      string
    Response    []byte
}
```

For production implementation, there is an important concurrency issue.

Two identical requests can arrive simultaneously:

```plaintext
Request A -----> Check key: not found
Request B -----> Check key: not found

Request A -----> Process payment
Request B -----> Process payment
```

A simple `SELECT` followed by `INSERT` is insufficient.

You need a database-enforced uniqueness constraint and an atomic claim operation.

For example:

```sql
INSERT INTO idempotency_keys (
    user_id,
    key,
    request_hash,
    status,
    expires_at
)
VALUES ($1, $2, $3, 'processing', $4)
ON CONFLICT (user_id, key) DO NOTHING
RETURNING id;
```

Only the request that successfully inserts the record owns the operation.

The other request must retrieve the existing record and handle its state.

**Important production consideration:** The idempotency record and the business operation should be coordinated transactionally whenever they share the same database.

For example, a payment ledger entry and its idempotency record can be committed in the same PostgreSQL transaction.

If an external payment provider is involved, a PostgreSQL transaction cannot atomically include the provider's operation. Use the provider's own idempotency mechanism as well, and design recovery for ambiguous outcomes.

### **1.6. HTTP methods and idempotency**

HTTP defines certain methods as idempotent by semantics.

| Method | Idempotent?     | Explanation                                    |
| ------ | --------------- | ---------------------------------------------- |
| GET    | Yes             | Retrieves information                          |
| HEAD   | Yes             | Retrieves headers                              |
| PUT    | Yes             | Replaces resource state                        |
| DELETE | Yes             | Repeated deletion has the same intended effect |
| POST   | Not necessarily | Often creates resources or performs actions    |
| PATCH  | Not necessarily | Depends on the operation                       |

An important detail: DELETE can return `404` on subsequent requests while still being idempotent. The final resource state remains unchanged.

### **1.7. Additional architectural concept: Exactly-once processing**

You will frequently encounter these delivery guarantees:

- At-most-once: An operation is delivered zero or one times.
- At-least-once: An operation is delivered one or more times.
- Exactly-once: An operation has exactly one effective outcome.

In distributed systems, true end-to-end exactly-once execution is extremely difficult.

For example, a message broker may deliver a message multiple times. Your application can make its processing effectively once-only through deduplication, database constraints, and transactions.

This is why idempotent consumers are essential in event-driven systems.

**Best practice:** Design important operations to tolerate repeated execution instead of assuming the network will deliver requests exactly once.

## **References**

- [RFC 9110 – HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110?utm_source=chatgpt.com)
- [Stripe – Idempotent requests](https://docs.stripe.com/api/idempotent_requests?utm_source=chatgpt.com)
- [AWS – Making retries safe with idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/?utm_source=chatgpt.com)

# **2. Service communication**

When an application consists of multiple services, those services need ways to exchange information and request operations.

There are two fundamental communication models.

## **2.1. Synchronous communication**

In synchronous communication, the caller sends a request and waits for the receiver to respond.

Example:

```plaintext
Client
  |
  v
Order Service
  |
  | HTTP request
  v
Payment Service
  |
  | HTTP response
  v
Order Service
  |
  v
Client
```

Imagine an e-commerce application:

1. The customer submits an order.
2. The Order Service needs to calculate the shipping cost.
3. It calls the Shipping Service.
4. It waits for the response.
5. It creates the order using the returned shipping cost.

The Order Service cannot complete this particular workflow until the Shipping Service responds.

### **Advantages**

- Straightforward request-response architecture.
- Immediate success or failure information.
- Easier to understand and debug.
- Good for operations requiring immediate results.

### **Disadvantages**

- The caller depends on the receiver being available.
- Slow services increase response latency.
- Failures can propagate between services.
- Too many sequential calls can significantly increase response times.

For example:

```plaintext
API Gateway:        50 ms
Order Service:     100 ms
Inventory Service: 300 ms
Payment Service:   500 ms
Shipping Service:  400 ms
```

If these operations happen sequentially, the total response time can exceed 1.3 seconds.

You can sometimes execute independent calls concurrently, but this introduces its own complexity.

## **2.2. Asynchronous communication**

In asynchronous communication, the sender sends a message without waiting for the receiver to finish processing it.

A message broker is commonly used.

```plaintext
Client
  |
  v
Order Service
  |
  | Publish message
  v
Message Broker
  |
  +------------------+
  |                  |
  v                  v
Inventory Worker   Email Worker
```

Consider the same e-commerce application.

After an order is created, you might need to:

- Send a confirmation email.
- Generate an invoice.
- Update analytics.
- Notify the warehouse.
- Send an SMS notification.

These operations generally don't need to finish before the API responds to the customer.

The Order Service publishes an event:

```json
{
  "event_id": "evt_123",
  "event_type": "order.created",
  "order_id": "order_456",
  "user_id": 123
}
```

The API can return:

```http
HTTP/1.1 201 Created
```

The consumers process the event independently.

### **Advantages**

- Services are less dependent on each other's availability.
- Long-running operations don't delay HTTP responses.
- Messages can be buffered during traffic spikes.
- Consumers can scale independently.
- One event can trigger multiple independent operations.

### **Disadvantages**

- Processing is not necessarily immediate.
- Failures and retries become more complicated.
- You need message storage and broker infrastructure.
- Debugging requires understanding multiple independent processes.
- Data consistency becomes more complicated.

### **2.3. An important distinction: asynchronous I/O vs asynchronous communication**

These are different concepts.

Consider:

```go
resp, err := httpClient.Do(req)
```

The Go runtime handles network I/O efficiently, and the application might use goroutines to execute concurrent requests.

However, this is still synchronous request-response communication from the application's perspective: the caller waits for the response.

Asynchronous communication means the sender doesn't wait for the receiver to complete the requested operation.

This distinction is important when discussing distributed systems.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com&sz=32)

Microsoft Learn+1

## **2.4. REST vs gRPC vs GraphQL vs SOAP**

These technologies solve somewhat different problems. They are not four interchangeable implementations of exactly the same architecture.

[5 API Performance Optimizing Techniques | Sina Riyahi](https://images.openai.com/static-rsc-4/XFqEysNgh-zGr03dXNLW1lkStPEOLWeyQTuK0Lj7PMWGg6YK9CihHEyXCW-9ImAs2I8frdurYI__4EdgM7IjRk6nLQZOj4Qh5M6EcwCKJKnJktRzY8ox6kzBWrQtmTh4Z8NqL8_mwZD7FCShdTk8FjGxUbo6pfW_t313cSVZW9k?purpose=inline)

**REST**

Resource-oriented APIs, usually HTTP with JSON.

Best for public APIs, web applications, mobile applications, and conventional CRUD operations.

[The Ultimate Guide to API Protocols: From REST to Real-Time | by Jeslur Rahman | Medium](https://images.openai.com/static-rsc-4/LYYeQXYccViAH_3L40XHKmtsyx-wsaB02Il3A8KGaem5FKzsEXmfO5MasrDK3OJDknp3H4VP6HqZd_7B8WVdQuYC12pjRbPgRgHIa6mIJclBLJv4usFLdONospPZ33AmLlkiD3E0Ejtu7-yIH6BSS2eRzMdr5HflOFjDpb_Gxvo?purpose=inline)

**gRPC**

Remote procedure calls using Protocol Buffers and HTTP/2.

Best for strongly typed internal service communication and streaming.

[React e Nest: implementando um Backend for Front-end | Alura](https://images.openai.com/static-rsc-4/2gFmbb2gMgTXe15znU7PJRiNaXFJWDm0a26CZHFNZ0PnvsyTkaNsMYTWj6e-nWW8VXYOuBdAWyNRDUyU6vbWCAp3B8LdypKEmRKrD1f0BReVb7FCCylIHcxLDxgYKMDOtj_UkZSA52ZewHjTCkyXfT1O0udnYr4pMjoJSBW8eKo?purpose=inline)

**GraphQL**

Query-oriented API technology where clients specify the data they need.

Best for complex frontend data requirements and aggregation across multiple resources.

[Canada Post Developer Program – Fundamentals of Canada Post Web Services](https://images.openai.com/static-rsc-4/LM-U8iHcykKXE3Fn7IoxTr45COC1eUbP1bXeF18wzKc8qxm7JenBLPXXS7LUlck3pBmIGHDvDA9mvcZCxWJa-_UPrNNIpGpzL2fCl-L68dLf6tVmPKS_7H1pHExkY3HzsFnZBi7eh374uikyHqosT6SJWfHmz8p0lpqQMmpJp0w?purpose=inline)

**SOAP**

XML-based messaging protocol with formal contracts and enterprise standards.

Common in legacy enterprise systems, financial institutions, and integrations with systems requiring WS-\* standards.

### **REST**

REST stands for Representational State Transfer.

It is an architectural style, not a protocol or a particular library.

A REST-style API exposes resources and uses HTTP semantics to manipulate them.

Example:

```http
GET /products/123
```

```http
POST /orders
```

```http
PUT /users/123
```

```http
DELETE /products/123
```

A typical response:

```json
{
  "id": 123,
  "name": "Winter Coat",
  "price": 120
}
```

Important REST concepts:

- Resource identification through URLs.
- HTTP methods and their semantics.
- Stateless communication.
- HTTP status codes.
- Cacheability.
- Resource representations.

**Practical recommendation:** REST over HTTP with JSON is an excellent default for most public-facing Go APIs.

### **gRPC**

gRPC is an RPC framework originally developed by Google.

Instead of thinking primarily in terms of resources and HTTP methods, you define services and their operations.

Example `.proto` file:

```protobuf
syntax = "proto3";

package payment;

service PaymentService {
  rpc CreatePayment(CreatePaymentRequest)
      returns (CreatePaymentResponse);
}

message CreatePaymentRequest {
  string order_id = 1;
  int64 amount = 2;
}

message CreatePaymentResponse {
  string payment_id = 1;
  string status = 2;
}
```

The `.proto` file defines the service contract.

You generate Go client and server code from it.

A Go service can then call another service through a generated client:

```go
response, err := paymentClient.CreatePayment(
    ctx,
    &pb.CreatePaymentRequest{
        OrderId: "order-123",
        Amount: 10000,
    },
)
```

One of gRPC's major advantages is its support for multiple communication patterns:

1. Unary: One request, one response.
2. Server streaming: One request, multiple responses.
3. Client streaming: Multiple requests, one response.
4. Bidirectional streaming: Both sides continuously exchange messages.

gRPC uses Protocol Buffers by default, which provide compact binary serialization and strongly typed contracts.

A useful distinction: gRPC is not inherently asynchronous messaging. A unary gRPC call is still synchronous request-response communication.

### **GraphQL**

GraphQL allows clients to request specific fields instead of receiving a predefined response structure.

Imagine a frontend needs:

- User information.
- Recent orders.
- Product information for each order.

With REST, it might need multiple endpoints:

```http
GET /users/123
GET /users/123/orders
GET /products/456
```

With GraphQL, it could send one query:

```graphql
query {
  user(id: "123") {
    name
    email

    orders {
      id
      total

      products {
        name
        price
      }
    }
  }
}
```

The server resolves the requested fields.

GraphQL is particularly useful when different clients need different combinations of data.

However, be aware of:

- N+1 database query problems.
- Query complexity and depth limits.
- Authorization at field and object levels.
- Caching complexity.
- Expensive nested queries.

GraphQL is not automatically faster than REST. It can reduce the number of client requests, but poorly designed resolvers can produce expensive backend workloads.

### **SOAP**

SOAP is a protocol for exchanging structured messages, usually represented using XML.

A SOAP request might look like:

```xml
<soap:Envelope>
  <soap:Body>
    <GetAccount>
      <AccountId>123</AccountId>
    </GetAccount>
  </soap:Body>
</soap:Envelope>
```

Important related standards include:

- WSDL: Describes available services and operations.
- WS-Security: Security mechanisms for SOAP messages.
- WS-ReliableMessaging: Messaging reliability standards.
- WS-Addressing: Addressing information for messages.

SOAP is especially relevant when integrating with older enterprise systems.

You probably won't choose it for a new Go microservice architecture unless there is a specific integration requirement.

### **Comparison**

| Characteristic        | REST                  | gRPC                              | GraphQL                                | SOAP                |
| --------------------- | --------------------- | --------------------------------- | -------------------------------------- | ------------------- |
| Primary model         | Resources             | Procedures                        | Queries                                | Messages/operations |
| Typical format        | JSON                  | Protobuf                          | JSON                                   | XML                 |
| Transport             | Usually HTTP          | HTTP/2                            | Usually HTTP                           | Often HTTP          |
| Contract              | OpenAPI commonly      | `.proto`                          | Schema                                 | WSDL                |
| Browser compatibility | Excellent             | Requires gRPC-Web for browser use | Excellent                              | Possible            |
| Streaming             | Additional mechanisms | Built-in                          | Subscriptions via additional transport | Standards-dependent |
| Complexity            | Low-medium            | Medium                            | Medium-high                            | High                |

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com&sz=32)

Microsoft Learn+2

## **2.5. How should you choose?**

Here is a realistic architecture:

| Communication requirement            | Suggested approach |
| ------------------------------------ | ------------------ |
| Frontend to backend                  | REST               |
| Mobile application to backend        | REST or GraphQL    |
| Internal Go service-to-service calls | REST or gRPC       |
| High-volume typed internal RPC       | gRPC               |
| Complex frontend data aggregation    | GraphQL            |
| Background jobs                      | Message queue      |
| Broadcasting business events         | Pub/sub            |
| Legacy enterprise integration        | SOAP if required   |
| Live notifications to browsers       | WebSocket          |

Don't introduce gRPC or GraphQL just because they are popular.

For many applications, REST plus a message broker is sufficient.

## **References**

- [Microsoft – Interservice communication](https://learn.microsoft.com/en-us/azure/architecture/microservices/design/interservice-communication?utm_source=chatgpt.com)
- [Google – gRPC documentation](https://grpc.io/docs/?utm_source=chatgpt.com)
- [GraphQL – Official documentation](https://graphql.org/learn/?utm_source=chatgpt.com)
- [REST architectural style – Roy Fielding's dissertation](https://ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm?utm_source=chatgpt.com)
- [W3C – SOAP specifications](https://www.w3.org/TR/soap/?utm_source=chatgpt.com)

# **3. Message queues and Pub/Sub**

Message queues and publish/subscribe are two fundamental messaging patterns used in distributed systems.

A message broker is an intermediary responsible for receiving, storing, routing, and delivering messages.

Popular technologies include:

[RabbitMQ: A Powerful Message Broker for Scalable Applications](https://images.openai.com/static-rsc-4/Tw-RC9j1cPRUkiiNYNdrZD0evCh5YvnMd8llFrtHCsJ6iu3LIpjdaO3fyenX2hso0UhD3aHmZ8BLMXrwn4TC2xzBrvbaxC_uptCHK3p-xf7s2mOQTMx7hbJHqNIW0q9WjAPvpjg_4VIfvII2B8V4YsPphWNuD6QGjDkpp-irt9g?purpose=inline)

**RabbitMQ**

Traditional message broker supporting queues, exchanges, routing, and acknowledgements.

[LinkedIn and Apache Kafka](https://images.openai.com/static-rsc-4/Qf_pyVbjl6VyXox2GiUSg1g5HuJSK4nGw_KRbhrki80L_USPOeWcSqcVzO79B5soQKSc0QoHyCd5z5_2oFfiXLtMjH4OtVJMpileWJ04ZZnEh_aSdLfNzkTQIBn1tNBGLZzIyRfsztHUfwmP23RlxmlXMT3HxvNRPuVzgYr9w_I?purpose=inline)

**Apache Kafka**

Distributed event streaming platform designed for durable, scalable event logs.

[NATS et JetStream : messaging cloud-native simple et rapide | SHPV](https://images.openai.com/static-rsc-4/n8UD5Rb8KFdJCYnzx4auSpZecYmzrYGvxPiqVrazf_rhAR1lpI9FPxO7J1XIqFf3E7JQU6kaaLlf-jmkthoNv6uG0bNtxvoSNKBfI--JojhCQj-9CEpsN9f8LEB701AsC1Oo7wWAtF4hC6vHqRbVrMGsD8JvuWqW8OkMDph6EMI?purpose=inline)

**NATS**

Lightweight messaging system with request-reply, pub/sub, and JetStream persistence.

[Redis - Spring 과 Redis 그리고 Message Queue | S/W Tech Blog](https://images.openai.com/static-rsc-4/vaXWS2UFFnox4JzMkd9uWEJg2INlHXLU14rsZqSr8sZkb4D-5zpTIAGy-xPP2Sk_5V2SA2s_a5MtqGBnFJYyR9O7v2L_yMEaw87h9lNcspxX2CA6jzWlfITupMEeuh00GQfSZUZTeBHx_zA03C9-7aYQMKVkmDu4TlA7mxlVmOY?purpose=inline)

**Redis**

Supports Pub/Sub, Streams, and other messaging-related capabilities.

## **3.1. Message queue: competing consumers**

Suppose your e-commerce application needs to generate invoices.

Instead of generating invoices during HTTP requests, you publish jobs to a queue.

```plaintext
                   +------------------+
                   |    Go API        |
                   +------------------+
                            |
                            v
                   +------------------+
                   |  Invoice Queue   |
                   +------------------+
                     /      |      \
                    /       |       \
                   v        v        v
                Worker 1 Worker 2 Worker 3
```

Each worker receives a message and processes it.

The important characteristic is that a particular message is normally assigned to one consumer within a competing-consumer group, rather than independently broadcast to all consumers.

This architecture provides:

- Load distribution.
- Background processing.
- Independent worker scaling.
- Buffering during traffic spikes.

For example, if 10,000 invoice-generation jobs arrive in a short period, the queue stores them while workers process them at a sustainable rate.

This is called **load leveling**.

## **3.2. Pub/Sub: publish and subscribe**

Now imagine you want multiple independent services to react when an order is created.

```plaintext
                    Order Service
                          |
                          v
                    Message Broker
                          |
                order.created topic
                   /      |      \
                  /       |       \
                 v        v        v
             Analytics  Inventory  Notification
               Service   Service      Service
```

Each subscriber receives its own copy of the published event, subject to the broker's delivery and subscription semantics.

This differs from competing consumers:

- Competing consumers distribute work among workers.
- Pub/sub distributes information to multiple subscribers.

A useful example:

When an order is created:

- Inventory Service reserves stock.
- Notification Service sends an email.
- Analytics Service updates reporting data.
- Shipping Service starts fulfillment preparation.

These services don't need to know about one another.

[image](https://www.google.com/s2/favicons?domain=https://www.rabbitmq.com&sz=32)

RabbitMQ+2

## **3.3. Queue vs Pub/Sub**

| Characteristic       | Work queue                                  | Pub/Sub                                        |
| -------------------- | ------------------------------------------- | ---------------------------------------------- |
| Message distribution | One competing consumer processes a delivery | Multiple subscribers receive events            |
| Main purpose         | Distribute tasks                            | Broadcast information                          |
| Typical example      | Generate invoices                           | Order created                                  |
| Scaling              | Add workers                                 | Add subscribers or subscriber instances        |
| Consumer failure     | Message can be redelivered                  | Depends on subscription persistence and broker |

A broker can support both patterns. RabbitMQ, for example, uses exchanges and queues to implement different routing patterns.

## **3.4. Important messaging concepts**

### **A. Acknowledgements (ACK)**

Suppose a worker receives a message.

It should not necessarily be considered successfully processed just because it was delivered.

Instead:

```plaintext
Broker
  |
  | Deliver message
  v
Worker
  |
  | Process task
  v
Database
  |
  | Commit successful transaction
  v
Worker
  |
  | ACK
  v
Broker
```

An ACK tells the broker that the consumer has completed processing the message.

If the worker crashes before acknowledging it, the broker can redeliver the message.

This is why consumers should be idempotent.

**Important:** Acknowledgement does not mean the entire business workflow is correct. It only tells the broker that the consumer considers the delivery handled.

### **B. Negative acknowledgement (NACK)**

A consumer can indicate that a message was not successfully processed.

Depending on broker configuration, it might:

- Requeue the message.
- Reject and discard it.
- Route it to a dead-letter queue.

Be careful with immediate requeue loops. A permanently failing message can consume resources indefinitely.

### **C. Dead-letter queue (DLQ)**

Imagine a message repeatedly fails because its payload is invalid.

Instead of retrying forever, move it to a dead-letter queue.

```plaintext
Main Queue
    |
    v
Worker
    |
    | Processing fails repeatedly
    v
Dead Letter Queue
    |
    v
Manual inspection / replay
```

A DLQ is useful for:

- Debugging failed messages.
- Investigating malformed data.
- Recovering from permanent errors.
- Replaying messages after fixing bugs.

### **D. Message durability**

A durable messaging architecture must consider several things:

- Is the queue or topic durable?
- Are messages persisted?
- Is the broker configured for reliable storage?
- Does the producer receive publisher confirmation?
- What happens if the broker crashes?

A durable queue alone does not automatically guarantee durable messages.

### **E. Ordering**

Some business processes require messages to be processed in order.

Example:

```plaintext
OrderCreated
OrderPaid
OrderShipped
OrderDelivered
```

If `OrderShipped` is processed before `OrderPaid`, the application might enter an invalid state.

Ordering guarantees vary by broker, partition, queue, and consumer configuration.

Don't assume that messages are globally ordered.

### **F. Backpressure**

Suppose messages arrive at 1,000 per second, but your workers can process only 300 per second.

The backlog grows.

A production messaging system should monitor:

- Queue depth.
- Oldest message age.
- Consumer throughput.
- Processing failures.
- Retry counts.
- Dead-letter queue size.

Adding workers may help, but only if the downstream database or external services can handle the additional load.

## **3.5. Implementing a Go consumer**

Here is a simplified conceptual example:

```go
func ProcessOrder(
    ctx context.Context,
    msg OrderCreatedEvent,
) error {
    return db.Transaction(ctx, func(tx pgx.Tx) error {
        // Check whether this event was already processed.

        // Reserve inventory.

        // Record successful event processing.

        return nil
    })
}
```

The important idea is that event processing and deduplication should be coordinated in the same transaction whenever they use the same database.

For example:

```sql
CREATE TABLE processed_events (
    event_id UUID PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

The worker can attempt to insert the event ID. If it already exists, the event has previously been processed.

For a production implementation, ensure the event-processing record and business changes are committed atomically. Also consider what happens if the database commits but the broker ACK fails: the message will be redelivered, and the event ID prevents duplicate business effects.

## **3.6. RabbitMQ vs Kafka**

These are frequently compared, but they are not identical products.

| Characteristic      | RabbitMQ                                    | Kafka                                      |
| ------------------- | ------------------------------------------- | ------------------------------------------ |
| Core model          | Message broker                              | Distributed event log                      |
| Message consumption | Queues and acknowledgements                 | Consumers read partitions                  |
| Message retention   | Typically removed after acknowledgement     | Retained according to configured policy    |
| Routing             | Exchanges, bindings, routing keys           | Topics and partitions                      |
| Replay              | Possible with suitable configuration        | Native log replay                          |
| Typical use         | Background jobs, task distribution, routing | Event streaming, analytics, data pipelines |

My recommendation for learning:

Start with RabbitMQ.

It provides a straightforward way to understand queues, consumers, acknowledgements, routing, and pub/sub.

Then learn Kafka when you need to understand event streaming, partitioning, consumer groups, and replayable event logs.

## **References**

- [RabbitMQ Tutorials – Go examples](https://www.rabbitmq.com/tutorials?utm_source=chatgpt.com)
- [RabbitMQ – Work Queues in Go](https://www.rabbitmq.com/tutorials/tutorial-two-go?utm_source=chatgpt.com)
- [RabbitMQ – Pub/Sub in Go](https://www.rabbitmq.com/tutorials/tutorial-three-go?utm_source=chatgpt.com)
- [Apache Kafka – Introduction](https://kafka.apache.org/intro?utm_source=chatgpt.com)
- [NATS Documentation](https://docs.nats.io/?utm_source=chatgpt.com)

# **4. Event-driven architecture and WebSocket**

These are related concepts, but they are not the same thing.

Event-driven architecture is an architectural approach for building systems that react to events.

WebSocket is a communication protocol that provides persistent, bidirectional communication between two endpoints.

Let's understand them separately.

## **4.1. Event-driven architecture (EDA)**

In a traditional request-oriented architecture, services call each other to request operations.

In event-driven architecture, services publish events describing things that have happened.

For example:

```plaintext
User registers
      |
      v
User Service
      |
      v
Publishes UserRegistered event
      |
      +----------------------+
      |                      |
      v                      v
Email Service          Analytics Service
      |                      |
      v                      v
Welcome email          Update statistics
```

The User Service doesn't need to know which services are interested in registration events.

It only needs to publish the event.

### **What is an event?**

An event is an immutable record of something that happened.

Examples:

```plaintext
UserRegistered
OrderCreated
PaymentCompleted
InventoryReserved
InvoiceGenerated
PasswordChanged
```

Events are usually represented using structured messages.

Example:

```json
{
  "id": "evt_123",
  "type": "payment.completed",
  "version": 1,
  "occurred_at": "2027-01-01T10:00:00Z",
  "data": {
    "payment_id": "pay_123",
    "order_id": "ord_456",
    "amount": 10000,
    "currency": "USD"
  }
}
```

Important fields:

- `id`: Unique event identifier.
- `type`: Event name.
- `version`: Event schema version.
- `occurred_at`: Event occurrence timestamp.
- `data`: Event payload.

### **4.2. Commands vs events**

This distinction is important.

A command asks someone to perform an action.

An event announces that something already happened.

| Command          | Event             |
| ---------------- | ----------------- |
| CreateOrder      | OrderCreated      |
| ChargePayment    | PaymentCharged    |
| ReserveInventory | InventoryReserved |
| SendEmail        | EmailSent         |

Commands:

- Express intent.
- Usually have a specific target.
- Can be rejected.

Events:

- Describe facts.
- Can have multiple subscribers.
- Should generally be immutable.

For example, `ChargePayment` is not the same as `PaymentCharged`.

The former requests a payment. The latter confirms that a payment has occurred.

## **4.3. Transactional Outbox Pattern**

This is one of the most important patterns in event-driven backend architecture.

Consider:

1. Order Service inserts an order into PostgreSQL.
2. It publishes `OrderCreated` to RabbitMQ.

What if the database transaction succeeds but publishing the message fails?

```plaintext
PostgreSQL: Order created successfully
RabbitMQ:   Publishing failed
```

Your order exists, but downstream services never hear about it.

The opposite order is also problematic:

```plaintext
RabbitMQ:   Event published
PostgreSQL: Transaction rolled back
```

Now other services receive an event describing an order that doesn't exist.

This is called the **dual-write problem**.

The Transactional Outbox Pattern solves this by writing the business data and the event into the same database transaction.

Example:

```sql
BEGIN;

INSERT INTO orders (
    id,
    user_id,
    total
)
VALUES (
    'ord_123',
    456,
    10000
);

INSERT INTO outbox_events (
    id,
    event_type,
    payload
)
VALUES (
    'evt_123',
    'order.created',
    '{"order_id":"ord_123"}'
);

COMMIT;
```

Both changes succeed or fail together.

A separate publisher process periodically reads unpublished events:

```plaintext
PostgreSQL
    |
    v
Outbox Table
    |
    v
Outbox Publisher
    |
    v
Message Broker
    |
    v
Consumers
```

After successful publishing, the publisher marks the event as published.

One subtle but important detail: publishing and marking an event as published cannot generally be made atomic across PostgreSQL and the broker. The publisher can crash after publishing but before updating the database.

Therefore, it may publish the same event again.

Consumers must be idempotent.

The outbox pattern provides reliable eventual publication, not magical exactly-once delivery.

### **4.4. Eventual consistency**

When multiple services maintain their own data, their databases might not be updated simultaneously.

Example:

```plaintext
Order Service
    |
    v
OrderCreated event
    |
    v
Inventory Service
    |
    v
Inventory reservation
```

Immediately after order creation, the order might exist while the inventory service has not yet reserved the products.

A short period of inconsistency is acceptable in many architectures.

Eventually, the services converge to a consistent state.

This is called eventual consistency.

You must design the business process around it.

For example, your frontend might display:

```plaintext
Order status: Processing
```

Then update it when inventory reservation succeeds.

### **4.5. Saga Pattern**

What happens when a business process involves several independent services?

Consider:

```plaintext
Create Order
    |
    v
Reserve Inventory
    |
    v
Charge Payment
    |
    v
Arrange Shipping
```

What if payment succeeds but shipping arrangements fail?

A database transaction cannot normally cover all these independent services.

The Saga Pattern models a long-running transaction as a sequence of local transactions, with compensating actions for failures.

Example:

| Operation         | Compensation      |
| ----------------- | ----------------- |
| Create order      | Cancel order      |
| Reserve inventory | Release inventory |
| Charge payment    | Refund payment    |
| Arrange shipment  | Cancel shipment   |

A saga can be:

- Choreography-based: Services react to events and coordinate through messages.
- Orchestration-based: A central coordinator tells services what to do.

Compensation is not always a perfect rollback. A refund, for example, is a new business operation, not the erasure of the original charge.

This pattern is especially useful in e-commerce, booking systems, payment workflows, and logistics.

## **4.6. WebSocket**

[Understanding WebSocket Connection (Simple Explanation) - DEV Community](https://images.openai.com/static-rsc-4/AEUs4Kv9X1352-LnOkfnIOZ8sv2wL_KffWwqaini95Wxys7RrQRjp0oWDACFJS12AXpXrrYxXxs-iQgG58d5GvB6x6Xf5lcXLx23h_jLAikZDfDueS1_KmQt8tDKloicGzmt2WcZc_0EKhgpn8H8EFMIMYm8y0dIIKYjEQmmQWI?purpose=inline)

[dev.to](https://dev.to/rajat10/understanding-websocket-connection-simple-explanation-5b15?utm_source=chatgpt.com)

HTTP traditionally follows a request-response model.

The client sends a request, the server responds, and the exchange ends.

WebSocket provides a persistent, bidirectional communication channel.

After an initial HTTP handshake, the connection is upgraded to WebSocket.

Example handshake:

```http
GET /ws HTTP/1.1
Host: example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: ...
Sec-WebSocket-Version: 13
```

After the handshake, both client and server can send messages independently.

### **Why use WebSocket?**

Imagine a trading application.

A user opens a dashboard showing live market prices.

Without WebSocket, the browser might periodically poll:

```plaintext
Every 2 seconds:
GET /market/prices
```

This creates unnecessary requests, particularly when no price changes occur.

With WebSocket:

```plaintext
Browser <=================> Backend
          Persistent
          connection
```

The backend can push price updates immediately.

Other use cases:

- Chat applications.
- Live notifications.
- Multiplayer games.
- Collaborative editing.
- Live dashboards.
- Tracking applications.
- Real-time trading interfaces.

### **Implementing WebSocket in Go**

A common Go library is Gorilla WebSocket.

Documentation: [github.com/gorilla/websocket](https://github.com/gorilla/websocket?utm_source=chatgpt.com)

A simplified server:

```go
var upgrader = websocket.Upgrader{
    CheckOrigin: func(r *http.Request) bool {
        return r.Header.Get("Origin") == "https://example.com"
    },
}

func HandleWebSocket(w http.ResponseWriter, r *http.Request) {
    conn, err := upgrader.Upgrade(w, r, nil)
    if err != nil {
        return
    }

    defer conn.Close()

    for {
        messageType, message, err := conn.ReadMessage()
        if err != nil {
            break
        }

        err = conn.WriteMessage(messageType, message)
        if err != nil {
            break
        }
    }
}
```

This is only an echo server, but it demonstrates the connection lifecycle.

A real application needs more architecture.

### **4.7. WebSocket architecture in production**

Consider a chat application:

```plaintext
                  Browser Clients
                 /       |       \
                v        v        v
             WS Server  WS Server  WS Server
                \        |        /
                 \       |       /
                  Message Broker
                         |
                         v
                     Chat Service
                         |
                         v
                      Database
```

A major challenge appears when users are connected to different WebSocket server instances.

Suppose:

- Alice connects to WebSocket Server A.
- Bob connects to WebSocket Server B.
- Alice sends Bob a message.

Server A cannot simply write to Bob's socket because Bob's connection belongs to Server B.

A shared messaging system can solve this.

Server A publishes a message to a broker. Server B receives it and forwards it through Bob's connection.

This architecture allows you to horizontally scale WebSocket servers.

### **4.8. WebSocket production considerations**

There are several things you should learn before using WebSocket in production.

**Connection lifecycle**

- Heartbeats and ping/pong.
- Detecting disconnected clients.
- Reconnection handling.
- Graceful server shutdown.

**Concurrency**

- Multiple goroutines must not write concurrently to the same connection without appropriate synchronization.
- Manage read and write loops carefully.
- Use bounded outbound channels to prevent unbounded memory growth.

**Scalability**

- Each connection consumes resources.
- Load balancing must support long-lived connections.
- Multiple instances need a shared event distribution mechanism when clients communicate across instances.

**Security**

- Authenticate connections.
- Validate the Origin header.
- Authorize individual subscriptions and actions.
- Limit message size and rate.
- Use WSS (WebSocket over TLS).

**Reliability**

WebSocket is not a durable messaging system.

If a client disconnects, it can miss messages.

If you need reliable message delivery, combine WebSocket with persistent message storage and a sequence-based resume mechanism.

For example:

```plaintext
Client reconnects
    |
    v
GET /messages?after=message_123
    |
    v
Fetch missed messages
    |
    v
Resume WebSocket
```

Also, WebSocket does not inherently solve multi-client event broadcasting. It only provides the communication channel.

## **References**

- [Martin Fowler – Event-Driven Architecture](https://martinfowler.com/articles/201701-event-driven.html?utm_source=chatgpt.com)
- [AWS – Transactional Outbox Pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html?utm_source=chatgpt.com)
- [Microsoft – Saga distributed transactions](https://learn.microsoft.com/en-us/azure/architecture/reference-architectures/saga/saga?utm_source=chatgpt.com)
- [RFC 6455 – The WebSocket Protocol](https://www.rfc-editor.org/rfc/rfc6455?utm_source=chatgpt.com)
- [Gorilla WebSocket](https://github.com/gorilla/websocket?utm_source=chatgpt.com)

# **5. Timeouts, Retries and Circuit Breakers**

These three patterns are essential for building reliable distributed applications.

They are particularly important because network communication is inherently unreliable.

## **5.1. Timeouts**

A timeout defines how long your application is willing to wait for an operation.

Imagine:

```plaintext
Order Service
     |
     | Request
     v
Payment Service
     |
     | Takes 30 seconds...
     v
Response
```

Should the Order Service wait for 30 seconds?

Probably not.

The payment service might be overloaded, experiencing database problems, or temporarily unavailable.

You need a timeout.

### **Types of timeouts**

Different layers can have different timeout configurations:

| Timeout                | Purpose                                         |
| ---------------------- | ----------------------------------------------- |
| Connection timeout     | Maximum time to establish a connection          |
| TLS handshake timeout  | Maximum time for TLS negotiation                |
| Request timeout        | Maximum time for an HTTP request                |
| Read timeout           | Maximum time to receive data                    |
| Write timeout          | Maximum time to send data                       |
| Database query timeout | Maximum time for a database operation           |
| Overall deadline       | Maximum time allowed for the complete operation |

### **Go implementation**

Go provides the `context` package for deadlines and cancellation.

Example:

```go
ctx, cancel := context.WithTimeout(
    context.Background(),
    3*time.Second,
)
defer cancel()

req, err := http.NewRequestWithContext(
    ctx,
    http.MethodGet,
    "https://payment-service/api/payments",
    nil,
)
if err != nil {
    return err
}

resp, err := httpClient.Do(req)
if err != nil {
    return err
}

defer resp.Body.Close()
```

The HTTP request is canceled when the deadline expires.

For an HTTP client, also configure transport-level timeouts appropriately:

```go
client := &http.Client{
    Timeout: 5 * time.Second,
}
```

The client timeout covers the overall HTTP exchange, including reading the response body.

Don't blindly use `context.Background()` inside application operations. Pass the incoming request context down through your handler, service, repository, and database calls.

### **Deadline propagation**

Suppose:

```plaintext
API Gateway: 5 seconds
    |
    v
Order Service
    |
    v
Payment Service
    |
    v
Bank API
```

If the gateway allows 5 seconds, the Order Service should not give the Payment Service a new independent 5-second deadline.

Otherwise, the total operation could exceed the original deadline.

Instead, propagate the context deadline.

The available time should decrease as the request travels through the system.

## **5.2. Retries**

A retry means attempting an operation again after a failure.

Not all failures are permanent.

Examples of temporary problems:

- Network interruption.
- Temporary DNS resolution failure.
- Service overload.
- Database connection interruption.
- HTTP 503 response.
- Rate limiting.

A retry can recover from these problems.

However, retrying every failure is a bad idea.

### **Retry strategy**

A typical retry strategy uses exponential backoff.

For example:

\\[ delay_n = \min(maxDelay, baseDelay \times 2^n) \\]

Suppose:

- Initial delay: 100 ms.
- Maximum delay: 5 seconds.
- Retry attempts: 5.

The delays might be:

```plaintext
Attempt 1: Immediate
Attempt 2: 100 ms
Attempt 3: 200 ms
Attempt 4: 400 ms
Attempt 5: 800 ms
```

### **Add jitter**

If thousands of services retry at exactly the same intervals, they may create another traffic spike.

This is called the thundering herd problem.

Jitter introduces randomness into retry delays.

For example:

```go
delay := baseDelay + time.Duration(
    rand.Int64N(int64(baseDelay)),
)
```

This is illustrative; production retry code should use a carefully selected backoff policy, bounded attempts, and a deadline.

### **When should you retry?**

Generally, consider retrying:

- Temporary network errors.
- HTTP 502.
- HTTP 503.
- HTTP 504.
- HTTP 429, respecting `Retry-After` when supplied.

Usually don't retry:

- HTTP 400.
- HTTP 401.
- HTTP 403.
- HTTP 404.
- Validation failures.
- Business rule violations.

Some errors require special treatment. For example, a 409 conflict might be transient in one application and a permanent business conflict in another.

**Critical rule:** Don't retry non-idempotent operations unless you have a mechanism that makes retries safe.

For example, retrying a payment request without an idempotency key could result in duplicate charges.

### **Go retry example**

Conceptually:

```go
func CallPaymentService(
    ctx context.Context,
) error {
    const maxAttempts = 4

    for attempt := 0; attempt < maxAttempts; attempt++ {
        err := callPayment(ctx)

        if err == nil {
            return nil
        }

        if !isRetryable(err) {
            return err
        }

        delay := time.Duration(100<<attempt) * time.Millisecond

        timer := time.NewTimer(delay)

        select {
        case <-ctx.Done():
            timer.Stop()
            return ctx.Err()

        case <-timer.C:
        }
    }

    return errors.New("payment service unavailable")
}
```

This is a simplified illustration, not a complete production retry implementation. It needs jitter, careful error classification, and proper preservation of the last error.

Also, retry policy should have one clear owner. If five layers each retry three times, a single logical request can generate up to \\(3^5 = 243\\) attempts.

## **5.3. Circuit Breaker**

A circuit breaker prevents an application from continuously calling a service that is failing.

It works similarly to an electrical circuit breaker.

There are three states:

**CLOSED**

Normal

Requests pass through normally. Failures are monitored.

**OPEN**

Blocking requests

When failures cross a threshold, requests are rejected immediately without calling the downstream service.

**HALF-OPEN**

Testing recovery

After a waiting period, a limited number of test requests are allowed. If successful, the breaker closes. If they fail, it opens again.

Example:

```plaintext
Order Service
     |
     v
Circuit Breaker
     |
     v
Payment Service
```

Suppose the Payment Service starts returning errors.

Without a circuit breaker:

```plaintext
Order Service
     |
     +---- Request ----> Payment Service (fails)
     |
     +---- Request ----> Payment Service (fails)
     |
     +---- Request ----> Payment Service (fails)
     |
     +---- Request ----> Payment Service (fails)
```

The Order Service continues consuming resources waiting for a service that cannot respond.

With a circuit breaker:

```plaintext
Order Service
     |
     v
Circuit Breaker (OPEN)
     |
     v
Reject immediately
```

This protects your application and gives the downstream service time to recover.

### **Implementing circuit breakers in Go**

A commonly used library is:

sony/gobreaker

[GitHub – sony/gobreaker](https://github.com/sony/gobreaker?utm_source=chatgpt.com)

Conceptual usage:

```go
cb := gobreaker.NewCircuitBreaker(
    gobreaker.Settings{
        Name:        "payment-service",
        MaxRequests: 3,
        Timeout:     10 * time.Second,
    },
)

result, err := cb.Execute(func() (any, error) {
    return callPaymentService()
})
```

For a production application, configure the failure thresholds, rolling window, recovery timeout, and half-open request limits according to the service's traffic and latency characteristics.

### **5.4. Combining all three**

A good architecture uses these patterns together.

```plaintext
Incoming Request
      |
      v
  Deadline
      |
      v
Circuit Breaker
      |
      v
 Retry Policy
      |
      v
HTTP / gRPC Client
      |
      v
 Downstream Service
```

The order and ownership matter. For example, a circuit breaker should observe the final outcome of the logical call rather than accidentally counting every retry as an independent user operation.

A typical flow:

1. Request arrives with a 5-second deadline.
2. Circuit breaker checks whether the service is healthy.
3. If open, reject immediately.
4. If closed, attempt the request.
5. If a retryable failure occurs, retry with bounded exponential backoff.
6. Stop when the operation succeeds, becomes non-retryable, or the deadline expires.

The complete retry budget must fit inside the remaining deadline.

## **References**

- [Microsoft – Transient fault handling](https://learn.microsoft.com/en-us/azure/architecture/best-practices/transient-faults?utm_source=chatgpt.com)
- [AWS Builders' Library – Timeouts, retries, and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/?utm_source=chatgpt.com)
- [Go – Context package](https://pkg.go.dev/context?utm_source=chatgpt.com)
- [Go – net/http](https://pkg.go.dev/net/http?utm_source=chatgpt.com)
- [sony/gobreaker](https://github.com/sony/gobreaker?utm_source=chatgpt.com)

# **6. Error handling and connection problems between services**

This subject is closely related to timeouts and retries, but it deserves separate attention.

The central idea is that **a remote service call is fundamentally different from a local function call**.

Consider:

```go
user := userService.GetUser(123)
```

A local function call normally executes within your process.

But:

```go
user, err := userClient.GetUser(ctx, 123)
```

The second operation depends on:

- DNS resolution.
- Network connectivity.
- TCP connection establishment.
- TLS negotiation.
- The remote server.
- Its application logic.
- Its database.
- The response being transmitted back.

Any of these steps can fail.

## **6.1. Categorizing errors**

A useful approach is to classify errors into categories.

| Category                     | Example                              | Typical handling                                   |
| ---------------------------- | ------------------------------------ | -------------------------------------------------- |
| Validation                   | Invalid email                        | Return 400                                         |
| Authentication               | Invalid token                        | Return 401                                         |
| Authorization                | Insufficient permission              | Return 403                                         |
| Not found                    | Product doesn't exist                | Return 404                                         |
| Business conflict            | Insufficient inventory               | Return 409 or domain-specific response             |
| Rate limit                   | Too many requests                    | Return 429                                         |
| Temporary dependency failure | Downstream unavailable               | Retry if safe, otherwise 503                       |
| Timeout                      | Downstream exceeded deadline         | Handle according to deadline and dependency policy |
| Internal error               | Unexpected panic or database failure | Log and return 500                                 |

Do not expose internal stack traces, database errors, or sensitive service details to API consumers.

## **6.2. Error propagation**

Imagine:

```plaintext
API Gateway
    |
    v
Order Service
    |
    v
Payment Service
    |
    v
Bank API
```

The Bank API returns an error.

Should the Order Service return the bank's raw error to the frontend?

No.

The Order Service should translate it into an appropriate domain-level error.

For example:

```json
{
  "error": {
    "code": "PAYMENT_UNAVAILABLE",
    "message": "Payment could not be processed at this time."
  }
}
```

Internally, however, you should preserve the original error for diagnosis.

## **6.3. Error wrapping in Go**

Go provides error wrapping using `%w`.

```go
func CreateOrder(ctx context.Context) error {
    err := reserveInventory(ctx)

    if err != nil {
        return fmt.Errorf(
            "create order: reserve inventory: %w",
            err,
        )
    }

    return nil
}
```

You can inspect the underlying error:

```go
if errors.Is(err, context.DeadlineExceeded) {
    // Handle timeout.
}
```

Or inspect a typed error:

```go
var pgErr *pgconn.PgError

if errors.As(err, &pgErr) {
    if pgErr.Code == "23505" {
        // Unique constraint violation.
    }
}
```

This is particularly useful when working with PostgreSQL through `pgx`.

## **6.4. Connection pooling**

Establishing network connections is relatively expensive.

Instead of creating a new connection for every database operation, applications maintain connection pools.

You already encounter this concept when working with `pgxpool`.

The same idea applies to HTTP clients.

In Go, reuse `http.Client` instances and their underlying transports.

```go
transport := &http.Transport{
    MaxIdleConns:        100,
    MaxIdleConnsPerHost: 20,
    IdleConnTimeout:     90 * time.Second,
}

client := &http.Client{
    Transport: transport,
    Timeout:   5 * time.Second,
}
```

Don't create a new HTTP client for every request.

### **Connection pool considerations**

For databases:

- Maximum connections.
- Minimum/maximum idle connections.
- Maximum connection lifetime.
- Maximum idle lifetime.
- Connection acquisition timeout.

For HTTP clients:

- Maximum idle connections.
- Maximum idle connections per host.
- Idle connection timeout.
- Connection timeout.
- TLS handshake timeout.
- Overall request timeout.

### **6.5. What happens when a service is unavailable?**

Consider a practical scenario.

Your Order Service depends on the Inventory Service.

The Inventory Service becomes unavailable.

Possible strategies include:

**Fail fast**

Return an error immediately rather than allowing requests to wait indefinitely.

**Retry**

Retry only if the failure is transient and the operation is safe to repeat.

**Circuit breaker**

Stop sending requests temporarily when the dependency is consistently failing.

**Fallback**

Use an alternative response or degraded functionality if the business permits it.

For example, an application might display cached product information even when the inventory service is unavailable.

But be careful: using stale inventory information to confirm an order could result in overselling.

**Queue for later processing**

If the operation can be delayed, store a durable command or job for later execution.

However, accepting an order without reserving inventory changes your business semantics. The user must understand that the order is pending rather than confirmed.

## **6.6. Bulkhead pattern**

Another useful resilience pattern is the Bulkhead Pattern.

The name comes from ship compartments.

If one compartment floods, the entire ship doesn't necessarily sink.

In backend systems, you isolate resources so that one failing dependency cannot consume all available resources.

Example:

```plaintext
Order Service
    |
    +---- Payment connection pool
    |
    +---- Inventory connection pool
    |
    +---- Shipping connection pool
```

If the Shipping Service becomes slow, its resource allocation should not exhaust all resources needed by Payment Service.

Practical implementations include:

- Separate connection pools.
- Bounded worker pools.
- Semaphores.
- Per-dependency concurrency limits.
- Separate queues.

In Go, a semaphore can be implemented using a buffered channel or `golang.org/x/sync/semaphore`.

## **6.7. Graceful degradation**

A system should ideally continue providing useful functionality when some dependencies fail.

Imagine a marketplace:

| Feature         | Dependency failure     | Possible behavior                       |
| --------------- | ---------------------- | --------------------------------------- |
| Product details | Recommendation service | Show product without recommendations    |
| Product details | Inventory service      | Show details, mark availability unknown |
| Checkout        | Payment service        | Reject or keep checkout pending         |
| Dashboard       | Analytics service      | Show cached or incomplete statistics    |
| Notifications   | Email service          | Queue notification for later            |

The key is to distinguish essential dependencies from optional ones.

## **References**

- [Go – Error handling and errors package](https://pkg.go.dev/errors?utm_source=chatgpt.com)
- [Go – HTTP Transport](https://pkg.go.dev/net/http?utm_source=chatgpt.com#Transport)
- [Microsoft – Bulkhead Pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/bulkhead?utm_source=chatgpt.com)
- [Microsoft – Health Endpoint Monitoring Pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/health-endpoint-monitoring?utm_source=chatgpt.com)
- [Google SRE Book – Handling Overload](https://sre.google/sre-book/handling-overload/?utm_source=chatgpt.com)

# **7. Logging and Distributed Tracing**

As applications become distributed, debugging becomes significantly more complicated.

In a monolithic application, a request might pass through several functions within one process.

In a distributed architecture, it might pass through several services, databases, message brokers, and background workers.

Consider:

```plaintext
Client
  |
  v
API Gateway
  |
  v
Order Service
  |
  +----------------------+
  |                      |
  v                      v
Payment Service     Inventory Service
  |                      |
  v                      v
External Bank        PostgreSQL
```

Suppose a customer reports:

"My order was created, but I never received a confirmation email."

How do you investigate?

- Did the API receive the request?
- Was the order created?
- Was the event published?
- Did the notification service receive it?
- Did email delivery fail?
- Was the message rejected by the email provider?

This is where logging, metrics, and distributed tracing become essential.

## **7.1. Logging**

Logging is the process of recording events and information about what happens inside your application.

A simple Go application might use:

```go
log.Println("Creating order")
```

But production applications should generally use structured logging.

### **Structured logging**

Instead of writing:

```plaintext
Payment failed for order 123 because of timeout
```

You record structured data:

```json
{
  "level": "error",
  "message": "Payment processing failed",
  "service": "order-service",
  "order_id": "123",
  "error": "context deadline exceeded",
  "timestamp": "2027-01-01T10:00:00Z"
}
```

Structured logging makes it easier to:

- Search logs by fields.
- Filter by service.
- Find errors associated with an order.
- Aggregate error counts.
- Build dashboards and alerts.

### **Log levels**

Common log levels include:

| Level | Purpose                              | Example                     |
| ----- | ------------------------------------ | --------------------------- |
| DEBUG | Detailed development information     | SQL query execution details |
| INFO  | Normal application events            | Order created               |
| WARN  | Unexpected but recoverable situation | Retry initiated             |
| ERROR | Operation failed                     | Payment processing failed   |
| FATAL | Application cannot continue          | Critical startup failure    |

Not every logging library uses exactly these levels.

### **Go structured logging**

Go provides `log/slog` in its standard library.

Example:

```go
logger := slog.New(
    slog.NewJSONHandler(
        os.Stdout,
        &slog.HandlerOptions{
            Level: slog.LevelInfo,
        },
    ),
)

logger.Info(
    "order created",
    "order_id", "123",
    "user_id", 456,
    "total", 10000,
)
```

You can also attach common fields:

```go
orderLogger := logger.With(
    "service", "order-service",
    "environment", "production",
)
```

Then:

```go
orderLogger.Info(
    "order created",
    "order_id", "123",
)
```

This reduces repetitive logging code.

### **What should you log?**

Useful information includes:

- Request received.
- Request completed.
- Request duration.
- HTTP status code.
- Authenticated user ID where appropriate.
- Service dependency calls.
- Retry attempts.
- Circuit breaker state changes.
- Database errors.
- Message publishing and consumption.
- Background job failures.

Avoid logging:

- Passwords.
- Access tokens.
- API secrets.
- Payment card details.
- Sensitive personal information.
- Entire request bodies without a justified and secure reason.

Also, be careful with high-cardinality fields and excessive debug logging. They can significantly increase logging costs.

## **7.2. Correlation IDs**

Imagine one HTTP request triggers three internal service calls.

You want to identify all logs belonging to that original request.

A correlation ID provides a common identifier.

Example:

```plaintext
Request ID: req_123
```

Your logs might look like:

```plaintext
API Gateway:
  request_id=req_123
  message=request received

Order Service:
  request_id=req_123
  message=creating order

Payment Service:
  request_id=req_123
  message=processing payment

Order Service:
  request_id=req_123
  message=order created
```

Now you can search for `req_123` and see the entire request flow.

### **Propagating correlation IDs**

For HTTP, you can propagate an identifier using a header:

```http
X-Request-ID: req_123
```

Your service reads it and includes it in subsequent requests.

However, there is an important distinction:

- A correlation ID groups related logs.
- A trace ID identifies a distributed trace.
- A span ID identifies an individual operation within a trace.

For modern distributed applications, distributed tracing is a more comprehensive solution than manually maintaining correlation IDs.

## **7.3. Metrics**

Logging tells you what happened in individual operations.

Metrics tell you how your system is behaving over time.

For example:

```plaintext
http_requests_total = 150000
http_request_duration_seconds = 0.25
http_errors_total = 120
database_connections_active = 18
```

Common metrics include:

| Metric             | Purpose                       |
| ------------------ | ----------------------------- |
| Request rate       | Requests per second           |
| Error rate         | Percentage of failed requests |
| Latency            | Request duration              |
| CPU usage          | Processor utilization         |
| Memory usage       | Memory consumption            |
| Queue depth        | Number of pending messages    |
| Consumer lag       | How far consumers are behind  |
| Active connections | Current connection count      |

A particularly useful practice is monitoring the RED method:

- Rate: How many requests are being processed?
- Errors: How many requests are failing?
- Duration: How long do requests take?

For infrastructure and resource monitoring, the USE method is also useful:

- Utilization.
- Saturation.
- Errors.

## **7.4. Distributed tracing**

Distributed tracing tracks a request as it travels across multiple services.

Instead of relying exclusively on log messages, tracing creates a structured representation of the complete execution path.

Consider:

```plaintext
Trace: trace_123

API Gateway
  |
  | Span 1: 20ms
  |
  v
Order Service
  |
  | Span 2: 100ms
  |
  +--------------------+
  |                    |
  v                    v
Payment Service    Inventory Service
  |                    |
  | Span 3: 500ms      | Span 4: 200ms
  |                    |
  v                    v
Bank API             Database
```

A trace contains multiple spans.

Each span represents an operation.

Examples:

- HTTP request received.
- Database query executed.
- HTTP request to another service.
- Message published.
- Background job processed.

A trace helps answer:

- Which service is responsible for the latency?
- Which dependency failed?
- How long did each operation take?
- Which operations were executed in parallel?
- Where did the request spend most of its time?

### **Trace ID and Span ID**

A trace has a unique trace ID.

Each individual span has its own span ID.

Spans can have parent-child relationships.

Example:

```plaintext
Trace ID: abc123

Span A: API Gateway
  Span ID: 001

  Span B: Order Service
    Span ID: 002
    Parent: 001

    Span C: Payment Service
      Span ID: 003
      Parent: 002
```

All three spans belong to the same trace.

## **7.5. OpenTelemetry**

[See OpenTelemetry: Project Status, How to Get Started and How to Drive Adoption at CNCF Cloud Native Tel Aviv](https://images.openai.com/static-rsc-4/igH4kB511MdWdmjN0p3kDqXk3Foqt8ntG65pxkseZhKY-hBcVcov96-B8Pviy6FULIZ5NYK9uzO18YaND0uURbLLm2dPCbexjxmYJS3EQTCdSuoVoNL1pGecPvUvQ2nHe8sSTVPOuCO96DE4IfaN4f7wlmrPWv_F85CUPIDF7Xk?purpose=inline)

**OpenTelemetry**

A vendor-neutral framework for generating, collecting, and exporting telemetry data.

Official website: [opentelemetry.io](https://opentelemetry.io/?utm_source=chatgpt.com)

OpenTelemetry is one of the most important technologies to learn for modern backend development.

It supports three primary telemetry signals:

1. Traces.
2. Metrics.
3. Logs.

It provides APIs and SDKs for instrumenting applications and exporting telemetry to observability platforms.

### **OpenTelemetry architecture**

**Go Backend Services**

OpenTelemetry instrumentation

**OTel Collector**

Receive, process, filter and export telemetry

**Traces**

Tempo / Jaeger

**Metrics**

Prometheus

**Logs**

Loki

The OTel Collector is optional, but commonly used in production. It can receive telemetry from multiple services and forward it to different backends.

Some popular observability tools:

[Grafana Logo PNG Vector (SVG) Free Download](https://images.openai.com/static-rsc-4/ag-J-VZpgPPkJqEhmVGAkTbl9XK9ng99Mg9CCwWgXCxYfE__I307gN90Myogd_PlMxdMbc5K9PSvwjrgEgy0O5VWQCyWbINEpq5KgWHDaxlhJqLiUIwHD3YyjU4bkPAYyOWwyhHNSK6RA0VnYNDncVx8HhukgvUiEWEQTwD0dvI?purpose=inline)

**Grafana**

Dashboards and visualization of metrics, logs and traces.

[Website](https://grafana.com/?utm_source=chatgpt.com)

[Fichier:Prometheus software logo.svg - Wikisource](https://images.openai.com/static-rsc-4/fepPjY_neWlerRDx3jGoMbIOODcqUKFP-xK4JCE9gDYjfgE0oZnQot03AShEimFI4xKFWOI5UkXjaTG5Dwy-Y6sHZ8WssrPUsV611AhkfF-bWCojn6LHVlZJ72EWwkfGYPP-yz9x7o0jRJ2iAd1ocItnGSxJJ8IUWLVCqGrrn3I?purpose=inline)

**Prometheus**

Metrics collection, querying and alerting.

[Website](https://prometheus.io/?utm_source=chatgpt.com)

[Distributed Tracing: The Abridged Guide](https://images.openai.com/static-rsc-4/j7iGVtGnNAB3ZA8cAcLkh_Q1cUo106gbV3MKIqoSJB9UH829OpUtJGqt9-ZDy6ffLLGO6v1xUZL3g1xA6UpOOnQWt-21ZCrfBBip1AGcfhiX-Ho69Ryd5TL5E8_Ma7Kf7WrWlCz09X81_Un9LTlUI5Ti5kZKlG6v53wpkAPJOvQ?purpose=inline)

**Jaeger**

Distributed trace storage and visualization.

[Website](https://www.jaegertracing.io/?utm_source=chatgpt.com)

[Deploy Loki (Grafana) \[Updated Jan ’26\]](https://images.openai.com/static-rsc-4/sjMN2hgkhFt1mMz0ljSNLYT15eJzOspYEm4DJez1vBiKIQz1n5I1ypIY49WXzUVqtuCBwY7yemIlBOAP5N6Aj9QzqenpFr_8kd7UoCa-J5NnrOLUbTaGunNIiEgb8IR0FtXKauaAny-khId9JTG6L5bak_lSU39AXqW0uP6_vxs?purpose=inline)

**Loki**

Log aggregation and querying.

[Website](https://grafana.com/oss/loki/?utm_source=chatgpt.com)

You don't necessarily need all of these products. They are examples of tools that can work together.

## **7.6. Instrumenting a Go application**

OpenTelemetry has official Go documentation:

[OpenTelemetry Go](https://opentelemetry.io/docs/languages/go/?utm_source=chatgpt.com)

A simplified example of creating a span:

```go
tracer := otel.Tracer("order-service")

func CreateOrder(ctx context.Context) error {
    ctx, span := tracer.Start(
        ctx,
        "CreateOrder",
    )
    defer span.End()

    err := processOrder(ctx)

    if err != nil {
        span.RecordError(err)
        span.SetStatus(
            codes.Error,
            "order processing failed",
        )

        return err
    }

    return nil
}
```

Notice that the context is passed to the next operation.

This is important because it allows tracing information to propagate across service boundaries.

When using an instrumented HTTP client or server, OpenTelemetry can automatically propagate trace context through HTTP headers.

The standard W3C Trace Context headers include:

```http
traceparent: 00-<trace-id>-<parent-id>-01
```

This allows different services, even if implemented in different programming languages, to participate in the same distributed trace.

### **7.7. Logs, metrics and traces: when to use each?**

| Signal  | Question it answers                                 |
| ------- | --------------------------------------------------- |
| Logs    | What happened?                                      |
| Metrics | How often is it happening?                          |
| Traces  | Where did it happen and how did the request travel? |

Example:

Your API suddenly becomes slow.

1. Metrics reveal that request latency increased from 200 ms to 3 seconds.
2. Traces reveal that most of the time is spent waiting for Payment Service.
3. Logs reveal that Payment Service is repeatedly timing out when calling an external provider.

These three signals complement each other.

## **7.8. SLI, SLO and SLA**

Another important observability-related topic is service reliability measurement.

**SLI (Service Level Indicator)**

A measurable indicator of service performance.

Examples:

- Percentage of successful HTTP requests.
- Request latency.
- Availability.
- Message processing delay.

**SLO (Service Level Objective)**

A target for an SLI.

Example:

```plaintext
99.9% of successful requests over 30 days.
```

**SLA (Service Level Agreement)**

A formal agreement with customers describing the service level and potentially consequences when the commitment is not met.

Example:

```plaintext
99.9% monthly availability,
with service credits for qualifying violations.
```

An SLO is an internal reliability target; an SLA is a contractual commitment.

### **Error budgets**

Suppose your availability SLO is 99.9%.

That means you have a 0.1% error budget.

If you consume the error budget too quickly, you may need to prioritize reliability work over new feature development.

This is an important concept in Site Reliability Engineering (SRE).

## **References**

- [OpenTelemetry – Official documentation](https://opentelemetry.io/docs/?utm_source=chatgpt.com)
- [OpenTelemetry – Go documentation](https://opentelemetry.io/docs/languages/go/?utm_source=chatgpt.com)
- [Go – log/slog](https://pkg.go.dev/log/slog?utm_source=chatgpt.com)
- [Grafana documentation](https://grafana.com/docs/?utm_source=chatgpt.com)
- [Prometheus documentation](https://prometheus.io/docs/?utm_source=chatgpt.com)
- [Google SRE Book](https://sre.google/sre-book/table-of-contents/?utm_source=chatgpt.com)
- [Google SRE Workbook](https://sre.google/workbook/table-of-contents/?utm_source=chatgpt.com)

# **8. Putting everything together: A practical architecture**

Now let's combine the concepts into one realistic application.

Imagine you're developing an e-commerce platform using Go, PostgreSQL, RabbitMQ, and Redis.

You have the following services:

- API Gateway
- User Service
- Order Service
- Payment Service
- Inventory Service
- Notification Service
- Background Workers

## **8.1. High-level architecture**

[System Design Secrets: Monolith vs. Microservices Explained | by Roopa Kushtagi | Medium](https://images.openai.com/static-rsc-4/7hKTkTrb1_Ln32oPX7SIVzC8Kez3_11V_LRMZy8LuSSKY8g3aS0rLoGInp8qN6UtnY5TSTIaa90Yu-7V-QLhqrv2iasdwLjZaRl8Kw145gGBlnULHS6kxJxQ_3a966_qZv9MCqowrOgfy3O8cy-MpHJU5TMkzMXOib_CVCNNgqM?purpose=inline)

[medium.com](https://medium.com/%40roopa.kushtagi/system-design-trade-offs-monolithic-vs-microservices-architecture-1e14a9fe9e99?utm_source=chatgpt.com)

The architecture might work as follows:

**Step 1: Customer creates an order**

The frontend sends:

```http
POST /orders
Idempotency-Key: order-request-123
```

The API Gateway forwards the request to Order Service.

**Step 2: Order Service processes the request**

- Validates the request.
- Checks the idempotency key.
- Creates the order in PostgreSQL.
- Writes an `OrderCreated` event into an outbox table.
- Commits the transaction.

**Step 3: Outbox publisher publishes the event**

The publisher reads the outbox table and publishes the event to RabbitMQ.

**Step 4: Different services consume the event**

- Inventory Service processes inventory reservation.
- Notification Service sends an email.
- Analytics Service updates statistics.

**Step 5: Payment processing**

Depending on your business requirements, payment can be initiated synchronously or asynchronously.

For example, if the customer must receive immediate confirmation that payment was authorized, the API might use a synchronous payment request.

If payment is a longer-running process, you can use an asynchronous workflow and return a pending status.

**Step 6: Reliability mechanisms**

Throughout the process:

- Timeouts prevent indefinite waiting.
- Retries handle transient failures.
- Circuit breakers protect services.
- Idempotency prevents duplicate operations.
- Dead-letter queues isolate repeatedly failing messages.
- Database transactions protect local consistency.

**Step 7: Observability**

OpenTelemetry traces the request and its downstream operations.

Structured logs record important events.

Prometheus collects metrics.

Grafana provides dashboards and alerts.

## **8.2. Which concepts are related?**

This is an important summary of how everything fits together.

| Problem                                                  | Relevant concepts         |
| -------------------------------------------------------- | ------------------------- |
| Client sends the same request twice                      | Idempotency               |
| Service needs immediate information from another service | Synchronous communication |
| Service needs to schedule background work                | Message queue             |
| Multiple services need to react to something             | Pub/sub and events        |
| Database transaction succeeds but event publishing fails | Transactional outbox      |
| Multiple services participate in one business workflow   | Saga                      |
| Network operation takes too long                         | Timeout and deadline      |
| Temporary network failure                                | Retry and backoff         |
| Downstream service is consistently failing               | Circuit breaker           |
| One dependency consumes too many resources               | Bulkhead                  |
| A request passes through multiple services               | Distributed tracing       |
| Application performance needs monitoring                 | Metrics                   |
| Investigating individual failures                        | Structured logging        |

# **9. Recommended practical learning roadmap**

Reading about these concepts is useful, but you will understand them much better by implementing a small distributed system.

Since you're learning Go backend development and already have experience with PostgreSQL and `pgx`, I recommend using the following technology stack:

## **Suggested learning stack**

[Golang testing terminal output with example](https://images.openai.com/static-rsc-4/7jpuO8AqVWF_hg1xA2_0LxDPBHXP88i263qW-AZW7OBJGB0CczxFIh7VYMuMgnF4RMOjSW7ASEjJtYZ9v5umfoWTNbK7m-FDQv-m9rj5XkOyzZfiRf0DD0lRB5kwTBj0kJHV8DVY1lmFS3reuHgjHFLiGlGNt1iTz_2GVGLrIdY?purpose=inline)

**Go** — Backend services and workers

[Testing with Go and PostgreSQL: ephemeral DBs (2024) - Michael Stapelberg](https://images.openai.com/static-rsc-4/020dIPNvTO35mCwnGysHl1CUVe1zwuUkwAL_tmxIJ9dYdNivpz_64P9oMx1aTwegA3sWkwBBw2-WVTb70KPLaJczWI4_JHku4_fwNWSwLRG5biF8KvTaYWx2CGYHSv6nVRKRO45LO01enVXfFi4J9lauFUPN1IlBr7pp3HyB8ww?purpose=inline)

**PostgreSQL + pgxpool** — Persistence

[RabbitMQ Logo PNG Transparent & SVG Vector - Freebie Supply](https://images.openai.com/static-rsc-4/zZY771-AFEgfu-jJZSXhxNjS15KjDj_laZHaNPKObeo3W6RVHyA4YeGv7RzGYpZepI6d25nEhKcxArcRUWsjly33GtYneJjbulFrE0a2mUCyBtjcecy7E9NRUD24YQ_efLWOTX8Fz1P_42HHOZsvPv6-EK_eeTtB7SvQhrvP_Es?purpose=inline)

**RabbitMQ** — Message broker

[AI-Discovered Flaw: Redis Flaw (CVE-2025-62507) Allows Remote Code Execution via Stack Buffer Overflow](https://images.openai.com/static-rsc-4/jZGzIH4cDTK2e5h3py_wMFHGzPdpqGPTYuMrEvEoVTP0-QcsLraGGaJvtQfvqlWPAewZNtyX3OZgBehPy5CzzUp77TbqAGkQOvehQ7pFDc5xI25FWlwLCFTiW5QoTrQ9Mfln7vwiaeBGbtB_N8p8KWAwgvAgenbchlT-FqmREuI?purpose=inline)

**Redis** — Optional caching and ephemeral data

[Opentelemetry Logo PNG Vectors Free Download](https://images.openai.com/static-rsc-4/pg5x9ryPjBO_nWCiZDgrvmGoA8UcH9w52xVjm38-15TaohxUUlQqtVSwTwbBty2uG9stTGz4D-4Kl0aan7BuOTzGU0iSNf01WnAXtQaRRytQojXvPBxjkkQX9zYA01ii49jcrpwg5VA2xESK39-Hhbvt7B7_4aVzvcEvK2I2joE?purpose=inline)

**OpenTelemetry** — Instrumentation

[Report: Grafana Labs Business Breakdown & Founding Story | Contrary Research](https://images.openai.com/static-rsc-4/uIB5gN-f8_FQfvwyOillpLvuEOq9PFfs0UqKBKB1m_Cr8dSJ3lCeNWUKg1vUxLPJJ8ZN9Om7QFVz_ksXtLCW5fo9-tq3zbUa5bO6IWYiG3XmWxYcTwopqetilOf92aThLl6ptNdFq16YOwCoS5Fv6vIszwBfmM3qXj1NIab6BvA?purpose=inline)

**Grafana + Prometheus + Jaeger** — Observability

[Learn How to Develop, Deploy, and Run Your Application with Docker | by Neeraj Kushwaha | Medium](https://images.openai.com/static-rsc-4/vpeCahKUt8HLTzNJcfyZuraqvPe4DYkQcZ6H_bYFxktcjGE9IzKNCy_2wzufjFg1CV4gCPUSKqyNqOP1LsjwqsGi_Ptm9bXovNu4KVQgDh00UrSckl0PXpeQz3Fy185kJss3Wgjsqi7965WWyoiWi3LAsk2u_qRKHUOJ4rIUl0s?purpose=inline)

**Docker Compose** — Local infrastructure

## **Suggested exercises**

**Practical implementation checklist**

0/9 completed

**1. Implement an idempotent payment endpoint**

Build POST /payments with PostgreSQL-backed idempotency keys. Test concurrent requests with the same key and verify that only one payment record is created.

**2. Build two Go services communicating over REST**

Create Order Service and Inventory Service. Implement HTTP communication, request validation, timeouts and error propagation.

**3. Introduce gRPC**

Replace one internal REST integration with gRPC. Define a .proto contract and generate Go clients and servers.

**4. Build a RabbitMQ work queue**

Create an invoice-generation worker. Add ACK/NACK handling, multiple workers, retries and a dead-letter queue.

**5. Implement pub/sub and event-driven communication**

Publish OrderCreated events and make separate Notification and Analytics consumers react to them.

**6. Implement the transactional outbox**

Store orders and outbox events in the same PostgreSQL transaction. Build a publisher that forwards pending events to RabbitMQ.

**7. Implement resilience patterns**

Introduce a deliberately slow or unavailable service. Test deadlines, exponential backoff, jitter, circuit breakers and bulkheads.

**8. Build a WebSocket notification system**

Create a Go WebSocket server. Broadcast notifications to connected clients and support reconnection and missed-message recovery.

**9. Introduce observability**

Add structured logging, OpenTelemetry instrumentation, distributed traces, Prometheus metrics and Grafana dashboards.

## **10. Additional resources worth studying**

These are particularly valuable for understanding the architectural reasoning behind the concepts rather than just learning how to use libraries.

**1. Designing Data-Intensive Applications — Martin Kleppmann**

[Becoming an ML (AI) Engineer in 2025 ...](https://images.openai.com/static-rsc-4/iIDGRjJtB14VMBuIEkQqGhoY4EWcKIL6PRVDijFSQDlhjN2So6b2OJJZnkisC1Ad2fY_BONGqsCBzZGg4NQqi4c7MPPEmjF6VuIlbxWeGeWBKQFjJyrUcKlGvmTRVKpM101kOMktr-9cPxsCiaRkbWeaS3dR0qbM66G2JS3_zco?purpose=inline)

One of the best books for understanding distributed systems, replication, partitioning, transactions, consistency, and stream processing.

Website: [dataintensive.net](https://dataintensive.net/?utm_source=chatgpt.com)

**2. Microservices Patterns — Chris Richardson**

[Microservices Patterns, Second Edition - Chris Richardson](https://images.openai.com/static-rsc-4/GkAUsZsnYNmpgBNmhGuMa9bxk1nwmsPTGsAFFpDhlRwYARXEuKMplrrXVw7IRGEwkCGgL3ryYuk36Rpk_Iyw_B_1_lUde_OyH5k7NXq8N2PXVPziTghIETp0ykH3dPeNPC3DuVkXYCoQVQjwcq8ujXAw1rkJfCXG3Hf-GtodF8I?purpose=inline)

Particularly useful for transactional outbox, Saga, API composition, and distributed transaction problems.

Website: [microservices.io/book](https://microservices.io/book?utm_source=chatgpt.com)

**3. Google Site Reliability Engineering**

[Beyond Automation: How SRE Mindset Fuels Cloud Success | by Blessy Moses | Medium](https://images.openai.com/static-rsc-4/vnKAWbKazpMzYLY_XahcT8N5YhZcJnvbE0JpDvSPZmWQA6oR8CqS9aP2Iabpdvas471zN4vzpBo4H33TNaMZtFb558y8X73fMykSBdDVEtKTXGOx4A7O4QlO6PbwkLxZ6D3qGYV7GPnZMC2MfF4aHMGArFDk47UIajyMEHA6Avk?purpose=inline)

Explains reliability, monitoring, alerting, error budgets, incident management, and production operations.

Free online: [Google SRE Book](https://sre.google/sre-book/table-of-contents/?utm_source=chatgpt.com)

**4. The Twelve-Factor App**

A concise collection of principles for building maintainable, deployable, cloud-native applications.

[12factor.net](https://12factor.net/?utm_source=chatgpt.com)

## **My final recommendations**

If I were prioritizing these subjects for becoming a stronger Go backend developer, I would focus on these five areas first:

1. **Idempotency and transaction management:** These are fundamental to building correct business systems, especially payment and order-processing systems.
2. **Asynchronous messaging and RabbitMQ:** Learn producers, consumers, ACKs, retries, DLQs, and the transactional outbox.
3. **Timeouts, retries, and circuit breakers:** Understand how to make service-to-service communication resilient.
4. **OpenTelemetry and observability:** Learn how to investigate problems in systems that consist of multiple services.
5. **Event-driven architecture and Saga:** Understand how to coordinate business processes across independent services.

I would postpone GraphQL and SOAP unless a particular project requires them. Learn REST thoroughly, then gRPC for internal communication.

One final architectural recommendation: **don't rush into microservices.** Implement these patterns in a modular monolith first, particularly idempotency, outbox, background workers, and observability. These concepts are useful even when your application runs as a single deployable Go service.

Understanding the underlying problems and trade-offs is considerably more valuable than simply knowing how to configure RabbitMQ, gRPC, or a circuit-breaker library.
