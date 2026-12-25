# Case Study 03 --- High-Performance Backend & Distributed API Rate Limiting

**Industry:** Enterprise software / customer-support technology

## Business challenge

Develop a high-performance backend system capable of handling
significant concurrent traffic while maintaining throughput, performance
and reliability. Uncontrolled request spikes could increase
infrastructure consumption.

## Engineering contribution

-   Architected and developed a backend system designed to handle
    approximately 25K--50K requests per second.
-   Designed and implemented a distributed API rate limiter using Redis
    and Lua scripting.
-   Implemented the Sliding Window Counter algorithm.
-   Used Redis Lua script execution to perform rate-limit operations
    atomically.
-   Helped protect backend services against excessive requests and
    traffic spikes.

## Reported outcomes

-   Approximately 10% reduction in infrastructure costs through API rate
    limiting.
-   Improved control over incoming traffic.
-   Better infrastructure utilisation under heavy concurrent workloads.

## Technologies

Redis, Lua, Sliding Window Counter, API rate limiting, distributed
systems and backend engineering.

## Consulting relevance

Demonstrates high-throughput backend engineering, concurrency-aware
distributed mechanisms and infrastructure cost optimisation.

## Publication note

The 25K--50K requests/second figure describes the backend system's
capacity; it should not be presented as an independently benchmarked
rate-limiter throughput unless separately verified. Company and product
names are intentionally anonymised.
