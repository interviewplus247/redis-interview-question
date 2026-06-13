# Redis Interview Questions & Answers

> A curated list of 150 Redis interview questions covering Fundamentals, Data Types, String Operations, Collections, Expiration & TTL, Persistence, Replication, Sentinel, Cluster, Transactions & Lua Scripting, Pub/Sub & Streams, and Caching & Performance — each with a clear explanation and Java (Jedis) code example where useful.

> **Note:** Code examples use Java with the [Jedis](https://github.com/redis/jedis) client. The same commands apply when using Lettuce, redis-cli, or any other Redis client.

---

### Table of Contents

<details open>
<summary>
Hide/Show table of contents
</summary>

| No. | Questions |
| --- | --------- |
|     | **Redis Fundamentals** |
| 1 | [What is Redis?](#what-is-redis) |
| 2 | [Why is Redis called an in-memory database?](#why-is-redis-called-an-in-memory-database) |
| 3 | [What are the key features of Redis?](#what-are-the-key-features-of-redis) |
| 4 | [How is Redis different from Memcached?](#how-is-redis-different-from-memcached) |
| 5 | [What are common use cases of Redis?](#what-are-common-use-cases-of-redis) |
| 6 | [What are the advantages and disadvantages of Redis?](#what-are-the-advantages-and-disadvantages-of-redis) |
| 7 | [How does Redis achieve high performance?](#how-does-redis-achieve-high-performance) |
| 8 | [Is Redis single-threaded or multi-threaded?](#is-redis-single-threaded-or-multi-threaded) |
| 9 | [How does Redis handle concurrent requests?](#how-does-redis-handle-concurrent-requests) |
| 10 | [What happens when Redis runs out of memory?](#what-happens-when-redis-runs-out-of-memory) |
| 11 | [What are Redis modules?](#what-are-redis-modules) |
| 12 | [What are the limitations of Redis?](#what-are-the-limitations-of-redis) |
| 13 | [Why is Redis faster than traditional databases?](#why-is-redis-faster-than-traditional-databases) |
| 14 | [What is the Redis event loop?](#what-is-the-redis-event-loop) |
| 15 | [How does Redis store data internally?](#how-does-redis-store-data-internally) |
|     | **Redis Data Types** |
| 16 | [What data types are supported by Redis?](#what-data-types-are-supported-by-redis) |
| 17 | [What is a Redis String?](#what-is-a-redis-string) |
| 18 | [What is the maximum size of a Redis String?](#what-is-the-maximum-size-of-a-redis-string) |
| 19 | [What are Redis Lists?](#what-are-redis-lists) |
| 20 | [What are Redis Sets?](#what-are-redis-sets) |
| 21 | [What are Redis Sorted Sets?](#what-are-redis-sorted-sets) |
| 22 | [What are Redis Hashes?](#what-are-redis-hashes) |
| 23 | [What are Bitmaps?](#what-are-bitmaps) |
| 24 | [What are HyperLogLogs?](#what-are-hyperloglogs) |
| 25 | [What are Redis Streams?](#what-are-redis-streams) |
| 26 | [What are Geospatial indexes in Redis?](#what-are-geospatial-indexes-in-redis) |
| 27 | [When would you use Strings?](#when-would-you-use-strings) |
| 28 | [When would you use Hashes?](#when-would-you-use-hashes) |
| 29 | [When would you use Lists?](#when-would-you-use-lists) |
| 30 | [When would you use Sets?](#when-would-you-use-sets) |
| 31 | [When would you use Sorted Sets?](#when-would-you-use-sorted-sets) |
| 32 | [Which data type is best for leaderboards?](#which-data-type-is-best-for-leaderboards) |
| 33 | [Which data type is best for session storage?](#which-data-type-is-best-for-session-storage) |
| 34 | [Which data type is best for chat applications?](#which-data-type-is-best-for-chat-applications) |
| 35 | [Which data type is best for user profiles?](#which-data-type-is-best-for-user-profiles) |
|     | **Redis String Operations** |
| 36 | [What is the difference between SET and SETEX?](#what-is-the-difference-between-set-and-setex) |
| 37 | [What is GETSET?](#what-is-getset) |
| 38 | [What are MGET and MSET?](#what-are-mget-and-mset) |
| 39 | [What is APPEND?](#what-is-append) |
| 40 | [How does INCR work?](#how-does-incr-work) |
| 41 | [What is INCRBY?](#what-is-incrby) |
| 42 | [What is DECR?](#what-is-decr) |
| 43 | [What is the use of SETNX?](#what-is-the-use-of-setnx) |
| 44 | [How can Strings be used as counters?](#how-can-strings-be-used-as-counters) |
| 45 | [How do you implement atomic counters in Redis?](#how-do-you-implement-atomic-counters-in-redis) |
|     | **Lists, Hashes, Sets & Sorted Sets** |
| 46 | [How would you implement a queue using Redis Lists?](#how-would-you-implement-a-queue-using-redis-lists) |
| 47 | [How would you implement a stack using Redis Lists?](#how-would-you-implement-a-stack-using-redis-lists) |
| 48 | [What is BLPOP?](#what-is-blpop) |
| 49 | [What is BRPOP?](#what-is-brpop) |
| 50 | [What are blocking list operations?](#what-are-blocking-list-operations) |
| 51 | [Why are Hashes memory efficient?](#why-are-hashes-memory-efficient) |
| 52 | [What is HSET?](#what-is-hset) |
| 53 | [What is HGETALL?](#what-is-hgetall) |
| 54 | [What is HMGET?](#what-is-hmget) |
| 55 | [What is HINCRBY?](#what-is-hincrby) |
| 56 | [How do Sets ensure uniqueness?](#how-do-sets-ensure-uniqueness) |
| 57 | [What is SADD?](#what-is-sadd) |
| 58 | [What is SISMEMBER?](#what-is-sismember) |
| 59 | [What is SUNION?](#what-is-sunion) |
| 60 | [What is SINTER?](#what-is-sinter) |
| 61 | [What is SDIFF?](#what-is-sdiff) |
| 62 | [What is ZADD?](#what-is-zadd) |
| 63 | [What is ZRANGE?](#what-is-zrange) |
| 64 | [What is ZRANK?](#what-is-zrank) |
| 65 | [What is ZINCRBY?](#what-is-zincrby) |
|     | **Expiration & TTL** |
| 66 | [What is TTL in Redis?](#what-is-ttl-in-redis) |
| 67 | [What is the EXPIRE command?](#what-is-the-expire-command) |
| 68 | [What is PEXPIRE?](#what-is-pexpire) |
| 69 | [What is the difference between EXPIRE and EXPIREAT?](#what-is-the-difference-between-expire-and-expireat) |
| 70 | [What happens when a key expires?](#what-happens-when-a-key-expires) |
| 71 | [How does Redis remove expired keys?](#how-does-redis-remove-expired-keys) |
| 72 | [What is lazy expiration?](#what-is-lazy-expiration) |
| 73 | [What is active expiration?](#what-is-active-expiration) |
| 74 | [How would you implement OTP storage using Redis?](#how-would-you-implement-otp-storage-using-redis) |
| 75 | [How would you implement session expiration using Redis?](#how-would-you-implement-session-expiration-using-redis) |
|     | **Persistence** |
| 76 | [What is Redis persistence?](#what-is-redis-persistence) |
| 77 | [What is RDB persistence?](#what-is-rdb-persistence) |
| 78 | [What is AOF persistence?](#what-is-aof-persistence) |
| 79 | [What are the advantages of RDB?](#what-are-the-advantages-of-rdb) |
| 80 | [What are the disadvantages of RDB?](#what-are-the-disadvantages-of-rdb) |
| 81 | [What are the advantages of AOF?](#what-are-the-advantages-of-aof) |
| 82 | [What are the disadvantages of AOF?](#what-are-the-disadvantages-of-aof) |
| 83 | [What is AOF rewrite?](#what-is-aof-rewrite) |
| 84 | [What is fsync?](#what-is-fsync) |
| 85 | [What are different fsync policies?](#what-are-different-fsync-policies) |
| 86 | [Can Redis use both RDB and AOF together?](#can-redis-use-both-rdb-and-aof-together) |
| 87 | [What happens during Redis restart?](#what-happens-during-redis-restart) |
| 88 | [How do you recover data after a crash?](#how-do-you-recover-data-after-a-crash) |
| 89 | [When would you choose RDB over AOF?](#when-would-you-choose-rdb-over-aof) |
| 90 | [When would you choose AOF over RDB?](#when-would-you-choose-aof-over-rdb) |
|     | **Replication** |
| 91 | [What is Redis replication?](#what-is-redis-replication) |
| 92 | [How does Redis replication work?](#how-does-redis-replication-work) |
| 93 | [What is primary-replica architecture?](#what-is-primary-replica-architecture) |
| 94 | [Is Redis replication synchronous or asynchronous?](#is-redis-replication-synchronous-or-asynchronous) |
| 95 | [What is PSYNC?](#what-is-psync) |
| 96 | [What is partial resynchronization?](#what-is-partial-resynchronization) |
| 97 | [What is full synchronization?](#what-is-full-synchronization) |
| 98 | [What happens when a replica reconnects?](#what-happens-when-a-replica-reconnects) |
| 99 | [How do you monitor replication lag?](#how-do-you-monitor-replication-lag) |
| 100 | [What are the benefits of replication?](#what-are-the-benefits-of-replication) |
|     | **Redis Sentinel** |
| 101 | [What is Redis Sentinel?](#what-is-redis-sentinel) |
| 102 | [Why do we need Sentinel?](#why-do-we-need-sentinel) |
| 103 | [How does Sentinel detect failures?](#how-does-sentinel-detect-failures) |
| 104 | [What is quorum in Sentinel?](#what-is-quorum-in-sentinel) |
| 105 | [How does automatic failover work?](#how-does-automatic-failover-work) |
| 106 | [What happens when the primary fails?](#what-happens-when-the-primary-fails) |
| 107 | [How do clients discover the new primary?](#how-do-clients-discover-the-new-primary) |
| 108 | [What is split brain?](#what-is-split-brain) |
| 109 | [How does Sentinel handle split brain scenarios?](#how-does-sentinel-handle-split-brain-scenarios) |
| 110 | [What are Sentinel limitations?](#what-are-sentinel-limitations) |
|     | **Redis Cluster** |
| 111 | [What is Redis Cluster?](#what-is-redis-cluster) |
| 112 | [Why is Redis Cluster needed?](#why-is-redis-cluster-needed) |
| 113 | [What are Redis hash slots?](#what-are-redis-hash-slots) |
| 114 | [Why are there 16384 hash slots?](#why-are-there-16384-hash-slots) |
| 115 | [How are keys distributed across cluster nodes?](#how-are-keys-distributed-across-cluster-nodes) |
| 116 | [What is key hashing?](#what-is-key-hashing) |
| 117 | [What is a hash tag in Redis Cluster?](#what-is-a-hash-tag-in-redis-cluster) |
| 118 | [What are MOVED redirects?](#what-are-moved-redirects) |
| 119 | [What are ASK redirects?](#what-are-ask-redirects) |
| 120 | [How does cluster rebalancing work?](#how-does-cluster-rebalancing-work) |
| 121 | [What happens if a node fails?](#what-happens-if-a-node-fails) |
| 122 | [How does Redis Cluster provide high availability?](#how-does-redis-cluster-provide-high-availability) |
| 123 | [What are cluster limitations?](#what-are-cluster-limitations) |
| 124 | [What commands are restricted in a cluster?](#what-commands-are-restricted-in-a-cluster) |
| 125 | [When would you choose Cluster over Sentinel?](#when-would-you-choose-cluster-over-sentinel) |
|     | **Transactions & Lua Scripting** |
| 126 | [What are Redis transactions?](#what-are-redis-transactions) |
| 127 | [What is MULTI?](#what-is-multi) |
| 128 | [What is EXEC?](#what-is-exec) |
| 129 | [What is DISCARD?](#what-is-discard) |
| 130 | [What is WATCH?](#what-is-watch) |
| 131 | [How does optimistic locking work in Redis?](#how-does-optimistic-locking-work-in-redis) |
| 132 | [Are Redis transactions ACID compliant?](#are-redis-transactions-acid-compliant) |
| 133 | [What happens if a command fails inside a transaction?](#what-happens-if-a-command-fails-inside-a-transaction) |
| 134 | [What are Redis Lua scripts?](#what-are-redis-lua-scripts) |
| 135 | [Why are Lua scripts atomic?](#why-are-lua-scripts-atomic) |
|     | **Pub/Sub & Streams** |
| 136 | [What is Redis Pub/Sub?](#what-is-redis-pubsub) |
| 137 | [How does Publish/Subscribe work?](#how-does-publishsubscribe-work) |
| 138 | [What is PUBLISH?](#what-is-publish) |
| 139 | [What is SUBSCRIBE?](#what-is-subscribe) |
| 140 | [What are the limitations of Pub/Sub?](#what-are-the-limitations-of-pubsub) |
| 141 | [What are Redis Streams (advanced)?](#what-are-redis-streams-advanced) |
| 142 | [What is XADD?](#what-is-xadd) |
| 143 | [What is XRANGE?](#what-is-xrange) |
| 144 | [What is XREAD?](#what-is-xread) |
| 145 | [What is a Consumer Group?](#what-is-a-consumer-group) |
|     | **Caching, Performance & Memory** |
| 146 | [What is the cache-aside pattern?](#what-is-the-cache-aside-pattern) |
| 147 | [What is cache stampede and how do you prevent it?](#what-is-cache-stampede-and-how-do-you-prevent-it) |
| 148 | [What is cache penetration and how do you prevent it?](#what-is-cache-penetration-and-how-do-you-prevent-it) |
| 149 | [What are Redis eviction policies (LRU, LFU, etc.)?](#what-are-redis-eviction-policies-lru-lfu-etc) |
| 150 | [How would you troubleshoot a Redis instance with high memory and high latency?](#how-would-you-troubleshoot-a-redis-instance-with-high-memory-and-high-latency) |

</details>

## Redis Fundamentals

1. ### What is Redis?

   **Redis** (REmote DIctionary Server) is an open-source, **in-memory data store** that can be used as a database, cache, message broker and queue. It is written in C and supports rich data structures — strings, lists, sets, sorted sets, hashes, bitmaps, HyperLogLogs, streams and geospatial indexes. Because Redis keeps data in memory and persists it to disk periodically (or via an append log), it achieves extremely low latency and very high throughput, processing millions of operations per second. It can run as a single server, in primary–replica setups, or as a sharded cluster.

   **[⬆ Back to Top](#table-of-contents)**

2. ### Why is Redis called an in-memory database?

   Redis stores all keys and values directly in **RAM** rather than on disk. Memory access is orders of magnitude faster than disk I/O, so reads and writes complete with microsecond latency. Redis uses disk only for **persistence** (periodic snapshots and append-only logs) so data can be recovered after a restart. This design — memory-resident data with optional disk persistence — is why it's called an in-memory database.

   **[⬆ Back to Top](#table-of-contents)**

3. ### What are the key features of Redis?

   Redis offers:

   - **Rich data types:** strings, lists, sets, sorted sets, hashes, bitmaps, HyperLogLogs, streams and geospatial indexes — enabling queue management (lists), ranking (sorted sets) or approximate cardinality (HyperLogLogs).
   - **Performance:** in-memory storage gives sub-millisecond operations and millions of requests per second.
   - **Persistence:** RDB snapshots and AOF logs save data to disk for durability.
   - **Replication:** primary–replica replication provides scalability and high availability.
   - **High availability:** Redis Sentinel monitors servers and performs automatic failover.
   - **Horizontal scaling:** Redis Cluster shards data across nodes using 16,384 hash slots.
   - **Atomicity and transactions:** single-key commands are atomic; `MULTI`/`EXEC` group commands.
   - **Pub/Sub and Streams:** built-in messaging and an append-only stream type for queues.

   **[⬆ Back to Top](#table-of-contents)**

4. ### How is Redis different from Memcached?

   Both are in-memory caches, but Redis offers far more:

   | Feature | Redis | Memcached |
   | --- | --- | --- |
   | Data types | Strings, lists, sets, sorted sets, hashes, bitmaps, HLL, streams | Strings only |
   | Persistence | Optional RDB/AOF to disk | None (data lost on restart) |
   | Replication | Built-in (primary–replica, Sentinel, Cluster) | External solutions required |
   | Transactions | `MULTI`/`EXEC` | Not supported |
   | Pub/Sub | Native pub/sub and streams | Not supported |
   | Eviction | LRU, LFU, TTL-based and more | LRU only |
   | Scripting | Lua server-side scripts | None |

   Choose Memcached for a pure, simple multi-threaded cache; choose Redis when you need data structures, persistence, replication or messaging.

   **[⬆ Back to Top](#table-of-contents)**

5. ### What are common use cases of Redis?

   Redis is versatile. Common use cases include:

   - **Caching:** database query results, session data or API responses.
   - **Queues and job management:** lists and streams implement task/message queues.
   - **Leaderboards and ranking:** sorted sets maintain scores with range queries.
   - **Pub/Sub messaging:** chat, notifications and real-time analytics.
   - **Distributed locks:** atomic operations or the Redlock algorithm across instances.
   - **Counting and rate limiting:** atomic counters via `INCR` and Lua scripts.
   - **Geospatial indexing:** location-based and proximity queries.
   - **Streams/logging:** event logs, message buses and time-series data.

   **[⬆ Back to Top](#table-of-contents)**

6. ### What are the advantages and disadvantages of Redis?

   **Advantages:**

   - **Performance:** in-memory operations are extremely fast.
   - **Rich data structures:** reduce the need for client-side serialization logic.
   - **Atomicity:** single commands are atomic; transactions provide group atomicity.
   - **Durability options:** RDB and AOF trade off durability vs performance.
   - **Scalability:** primary–replica and cluster modes scale out.
   - **Simplicity:** human-readable commands, easy installation.

   **Disadvantages:**

   - **Memory consumption:** all data lives in RAM, so large datasets are costly.
   - **Single-threaded execution:** CPU-heavy operations can bottleneck the event loop.
   - **Persistence trade-offs:** RDB can lose data between saves; AOF can slow writes.
   - **Limited querying:** no relational joins or ad-hoc SQL-style queries.

   **[⬆ Back to Top](#table-of-contents)**

7. ### How does Redis achieve high performance?

   Redis optimizes performance through several mechanisms:

   - **In-memory storage:** all data is in RAM, avoiding disk-seek latency.
   - **Single-threaded event loop:** non-blocking I/O avoids context-switch overhead and lock contention.
   - **Efficient data structures:** compact internal encodings (SDS strings, ziplists, skip lists, hash tables).
   - **Pipelining:** clients send many commands without waiting for each reply, cutting round-trips.
   - **I/O multiplexing:** asynchronous epoll/kqueue handles thousands of connections cheaply.

   **[⬆ Back to Top](#table-of-contents)**

8. ### Is Redis single-threaded or multi-threaded?

   Core **command execution is single-threaded** — all commands run in one event loop to guarantee atomicity and simplicity. However, certain background tasks (AOF rewrites, RDB persistence, key eviction, lazy freeing) use separate threads or child processes. Since **Redis 6**, network I/O (reading/writing socket data) can be handled by multiple threads to reduce latency, but the actual execution of each command still happens in the single main thread.

   **[⬆ Back to Top](#table-of-contents)**

9. ### How does Redis handle concurrent requests?

   Because command execution is single-threaded, Redis processes **one command at a time** per instance. The event loop reads requests from clients, parses them, executes the matching command, and writes the response. This design eliminates race conditions and guarantees atomicity without locks. Concurrency at scale is achieved by running multiple Redis instances, using **pipelining**, or **sharding** via Redis Cluster.

   **[⬆ Back to Top](#table-of-contents)**

10. ### What happens when Redis runs out of memory?

    When Redis reaches the configured `maxmemory` limit, it either returns an error or **evicts keys** based on the eviction policy. Policies are: `noeviction` (return errors), `allkeys-lru`, `allkeys-lfu`, `allkeys-random`, `volatile-lru`, `volatile-lfu`, `volatile-random` and `volatile-ttl`. The `allkeys-*` variants consider every key; `volatile-*` variants only consider keys with a TTL set. `allkeys-lru` is a common default for cache workloads.

    **[⬆ Back to Top](#table-of-contents)**

11. ### What are Redis modules?

    Redis modules are **extensions written in C** that add new data types and commands. Examples: **RediSearch** (full-text search), **RedisJSON** (JSON documents), **RedisGraph** (graph operations), **RedisBloom** (probabilistic structures) and **RedisTimeSeries**. Modules extend functionality beyond the built-in commands while using the same protocol. Load them with the `loadmodule` config directive or the `MODULE LOAD` command at runtime.

    **[⬆ Back to Top](#table-of-contents)**

12. ### What are the limitations of Redis?

    - **Memory bound:** all data must fit in RAM; large datasets need significant memory.
    - **Single-threaded CPU:** CPU-bound operations (heavy Lua scripts, large set operations) block the event loop.
    - **No cross-slot multi-key transactions in Cluster:** keys in different hash slots cannot be combined in one transaction.
    - **Lack of complex querying:** no SQL, joins or ad-hoc filtering — done client-side.
    - **Limited access control:** authentication and TLS exist, but fine-grained RBAC is minimal (ACLs improved in Redis 6).

    **[⬆ Back to Top](#table-of-contents)**

13. ### Why is Redis faster than traditional databases?

    Traditional databases rely on disk I/O, query planning and locking to guarantee ACID properties. Redis stores data **in memory** and uses a **single-threaded execution model**, avoiding disk seeks, lock contention and context switching. Its data structures are optimized for fast lookup and update, and commands execute sequentially. As a result Redis serves commands in microseconds and reaches millions of operations per second.

    **[⬆ Back to Top](#table-of-contents)**

14. ### What is the Redis event loop?

    The event loop is the **core of the Redis runtime**. It continuously listens for new connections, reads commands from existing connections, executes them, and writes responses back. It uses non-blocking **I/O multiplexing** (epoll on Linux, kqueue on BSD/macOS) to manage thousands of sockets concurrently. Because the loop runs in a single thread, each command executes atomically and consistency is guaranteed without locks.

    **[⬆ Back to Top](#table-of-contents)**

15. ### How does Redis store data internally?

    Redis stores each key in a top-level **hash table** of key–value pairs. Depending on type and size, values use different encodings to save memory:

    - **Strings:** simple dynamic strings (SDS) tracking length and capacity; large values stored raw.
    - **Lists:** small lists use a compact `listpack`/`ziplist`; large lists use a quicklist (linked list of listpacks).
    - **Sets:** small integer-only sets use `intset`; otherwise `listpack` or a hash table.
    - **Sorted sets:** a **hash table** (O(1) member lookup) combined with a **skip list** (ordered range queries).
    - **Hashes:** small hashes use `listpack`; large ones use a hash table.
    - **Streams:** stored as radix trees of entries.

    Redis chooses encodings automatically based on configured size thresholds.

    **[⬆ Back to Top](#table-of-contents)**


## Redis Data Types

16. ### What data types are supported by Redis?

    Redis supports:

    - **Strings:** simplest type; binary-safe, up to 512 MB.
    - **Lists:** ordered string collections; push/pop at both ends; queues and stacks.
    - **Sets:** unordered unique strings; union/intersection/difference.
    - **Sorted Sets (ZSET):** members with floating-point scores, kept ordered; range queries.
    - **Hashes:** field→value maps; efficient for objects with many fields.
    - **Bitmaps:** strings treated as bit arrays for flags/counters.
    - **HyperLogLogs:** probabilistic cardinality estimation with minimal memory.
    - **Streams:** append-only logs with consumer groups and blocking reads.
    - **Geospatial indexes:** store and query coordinates.

    **[⬆ Back to Top](#table-of-contents)**

17. ### What is a Redis String?

    A Redis string is a **binary-safe sequence of bytes up to 512 MB**. It can store text, numbers or binary data (JSON, serialized objects, images). Commands like `SET`, `GET`, `APPEND` and `STRLEN` operate on strings, and since strings can hold numbers, Redis offers atomic `INCR`/`INCRBY`/`DECR` for counters and rate limiting.

    ```java
    Jedis jedis = new Jedis("localhost", 6379);
    jedis.set("user:42:name", "Alice");
    String name = jedis.get("user:42:name");   // "Alice"
    jedis.incr("page:views");                  // atomic counter
    ```

    **[⬆ Back to Top](#table-of-contents)**

18. ### What is the maximum size of a Redis String?

    A Redis string can hold up to **512 MB** of data. However, very large strings consume significant memory and slow down replication and persistence (a single key must be transferred/saved as a unit). For large values, consider splitting them into multiple keys, using a hash, or compressing the value client-side.

    **[⬆ Back to Top](#table-of-contents)**

19. ### What are Redis Lists?

    Redis lists are **ordered collections of strings** implemented as quicklists (linked lists of listpacks). You can push to the head (`LPUSH`) or tail (`RPUSH`) in O(1) and pop from either end (`LPOP`/`RPOP`). Lists are ideal for queues, stacks, recent-activity feeds and message buffers. A list can hold up to 2³² − 1 elements.

    ```java
    jedis.rpush("task:queue", "task1", "task2");  // enqueue
    String task = jedis.lpop("task:queue");        // dequeue -> "task1"
    ```

    **[⬆ Back to Top](#table-of-contents)**

20. ### What are Redis Sets?

    A set is an **unordered collection of unique strings**. It supports O(1) add (`SADD`), remove (`SREM`) and membership test (`SISMEMBER`), plus server-side set operations: union (`SUNION`), intersection (`SINTER`) and difference (`SDIFF`). Use sets for unique items such as tags or user IDs.

    ```java
    jedis.sadd("post:1:tags", "java", "redis", "java");  // "java" stored once
    boolean tagged = jedis.sismember("post:1:tags", "redis");  // true
    ```

    **[⬆ Back to Top](#table-of-contents)**

21. ### What are Redis Sorted Sets?

    Sorted sets (ZSET) are like sets but associate each member with a **floating-point score**, keeping members ordered by score. Add/update with `ZADD`, query by index (`ZRANGE`) or score (`ZRANGEBYSCORE`), get a rank (`ZRANK`) and increment scores (`ZINCRBY`). They are ideal for leaderboards, priority queues and time-ordered events.

    ```java
    jedis.zadd("leaderboard", 100, "alice");
    jedis.zadd("leaderboard", 200, "bob");
    List<String> top = jedis.zrevrange("leaderboard", 0, 2);  // [bob, alice]
    ```

    **[⬆ Back to Top](#table-of-contents)**

22. ### What are Redis Hashes?

    A hash is a **map of string fields to string values** — like a dictionary. Hashes are memory-efficient for small objects (listpack encoding) and let you read/update individual fields. Use them to represent objects such as user profiles.

    ```java
    jedis.hset("user:42", "name", "Alice");
    jedis.hset("user:42", "age", "30");
    jedis.hincrBy("user:42", "age", 1);          // 31
    Map<String, String> user = jedis.hgetAll("user:42");
    ```

    **[⬆ Back to Top](#table-of-contents)**

23. ### What are Bitmaps?

    Bitmaps treat a Redis **string as a bit array**. Commands like `SETBIT`, `GETBIT` and `BITCOUNT` manipulate or count bits. They're useful for compact boolean tracking — e.g., daily active users, feature flags, or bitwise analytics.

    ```java
    // Mark user 1023 as active today
    jedis.setbit("active:2026-06-12", 1023, true);
    long activeCount = jedis.bitcount("active:2026-06-12");
    ```

    **[⬆ Back to Top](#table-of-contents)**

24. ### What are HyperLogLogs?

    **HyperLogLog (HLL)** is a probabilistic structure that estimates the number of **unique items (cardinality)** in a set using only ~12 KB of memory, with a standard error around 0.81%. `PFADD` adds elements; `PFCOUNT` returns the approximate cardinality; `PFMERGE` combines HLLs. It cannot list the individual elements — only count them.

    ```java
    jedis.pfadd("visitors:2026-06-12", "user1", "user2", "user1");
    long unique = jedis.pfcount("visitors:2026-06-12");  // ~2
    ```

    **[⬆ Back to Top](#table-of-contents)**

25. ### What are Redis Streams?

    Streams are an **append-only log** data structure (Redis 5+). Each entry has a unique ID (timestamp-sequence) and one or more field–value pairs. Producers append with `XADD`; consumers read with `XRANGE`, `XREAD` or `XREADGROUP`. **Consumer groups** let multiple consumers process and acknowledge messages in parallel. Streams combine the strengths of lists and pub/sub: persistence, range queries and fault-tolerant consumer groups.

    ```java
    Map<String, String> entry = Map.of("sender", "alice", "text", "Hello");
    StreamEntryID id = jedis.xadd("messages", StreamEntryID.NEW_ENTRY, entry);
    ```

    **[⬆ Back to Top](#table-of-contents)**

26. ### What are Geospatial indexes in Redis?

    Redis stores and queries geographic coordinates on top of a sorted set (geohash-encoded scores). `GEOADD` adds longitude–latitude pairs; `GEOSEARCH`/`GEORADIUS` find members within a radius; `GEODIST` computes the distance between two members.

    ```java
    jedis.geoadd("cities", 77.2090, 28.6139, "Delhi");
    jedis.geoadd("cities", 72.8777, 19.0760, "Mumbai");
    double km = jedis.geodist("cities", "Delhi", "Mumbai", GeoUnit.KM);  // ~1150
    ```

    **[⬆ Back to Top](#table-of-contents)**

27. ### When would you use Strings?

    Use strings when you need **simple key–value storage, counters or atomic increments**: caching JSON/HTML responses, storing session tokens, implementing counters (`INCR`/`INCRBY`), toggling feature flags or storing binary blobs.

    **[⬆ Back to Top](#table-of-contents)**

28. ### When would you use Hashes?

    Use hashes for **objects with multiple fields** — user profiles, product details, configuration objects. Instead of many top-level keys, group fields under one key and read/update them individually with `HGET`, `HSET`, `HMGET`. Hashes are memory-efficient for small field counts thanks to listpack encoding.

    **[⬆ Back to Top](#table-of-contents)**

29. ### When would you use Lists?

    Use lists for **ordered collections with push/pop at the ends**: message/job queues, recent-activity feeds, undo history, chat buffers, stacks and deques. Blocking commands (`BLPOP`, `BRPOP`) let consumers wait for new elements without busy-polling.

    **[⬆ Back to Top](#table-of-contents)**

30. ### When would you use Sets?

    Use sets for **unique items and set algebra**: unique user IDs for a campaign, post tags, mutual friends (intersection), suggested friends (difference), unique IPs, or membership checks (`SISMEMBER`). Performing union/intersection/difference on the server reduces network round-trips.

    **[⬆ Back to Top](#table-of-contents)**

31. ### When would you use Sorted Sets?

    Use sorted sets when items must be **kept in order with ranking or range queries**: leaderboards (rank by score), time series (score = timestamp), rate limiting (score = event time), priority queues (score = priority) and scheduling. Get top-N with `ZREVRANGE` and a member's rank with `ZRANK`.

    **[⬆ Back to Top](#table-of-contents)**

32. ### Which data type is best for leaderboards?

    **Sorted sets (ZSET).** Each player's score is the ZSET score. Update with `ZINCRBY`, fetch top players with `ZREVRANGE ... WITHSCORES`, and get a player's rank with `ZREVRANK`. Equal scores break ties lexicographically, and range queries are efficient.

    ```java
    jedis.zincrby("game:leaderboard", 50, "alice");        // add 50 points
    List<Tuple> top10 = jedis.zrevrangeWithScores("game:leaderboard", 0, 9);
    Long rank = jedis.zrevrank("game:leaderboard", "alice"); // 0-based, best first
    ```

    **[⬆ Back to Top](#table-of-contents)**

33. ### Which data type is best for session storage?

    **Strings or hashes.** A simple session token can be stored as a string holding serialized session data. For structured data (user ID, roles, timestamps), a hash lets you update fields individually. Always attach a TTL with `EXPIRE`/`SETEX` so sessions clean themselves up.

    ```java
    jedis.hset("session:abc", Map.of("userId", "42", "role", "user"));
    jedis.expire("session:abc", 1800);  // 30-minute session
    ```

    **[⬆ Back to Top](#table-of-contents)**

34. ### Which data type is best for chat applications?

    **Lists or streams.** Lists implement simple message buffers — append with `RPUSH`, trim old messages with `LTRIM`, and consume with blocking `BRPOP`. Streams add persistence, message IDs, consumer groups and acknowledgment, making them better for distributed chat with multiple consumers and message replay.

    **[⬆ Back to Top](#table-of-contents)**

35. ### Which data type is best for user profiles?

    **Hashes.** Store each profile as a hash, allowing per-field reads, updates and increments, plus `HGETALL` to fetch everything. They're memory-efficient for small field counts and map naturally to structured objects.

    ```java
    jedis.hset("user:42", Map.of(
        "username", "alice",
        "email", "alice@example.com",
        "age", "30"));
    jedis.hincrBy("user:42", "age", 1);   // birthday -> 31
    ```

    **[⬆ Back to Top](#table-of-contents)**


## Redis String Operations

36. ### What is the difference between SET and SETEX?

    `SET key value` stores a string **without expiration**. `SETEX key seconds value` sets the value **and** a TTL in seconds; after the TTL the key is auto-deleted. Since Redis 2.6.12, `SET` accepts options to combine both in one atomic command.

    ```java
    jedis.set("user:42:name", "Alice");
    jedis.setex("otp:login", 60, "123456");                  // expires in 60s
    jedis.set("lock:res", "token", SetParams.setParams().nx().ex(30)); // SET ... NX EX 30
    ```

    **[⬆ Back to Top](#table-of-contents)**

37. ### What is GETSET?

    `GETSET key value` atomically sets `key` to `value` and **returns the old value** in one round-trip. (It's now deprecated in favor of `SET key value GET`, but still widely seen.)

    ```java
    jedis.set("counter", "5");
    String old = jedis.getSet("counter", "10");  // returns "5", counter is now 10
    ```

    **[⬆ Back to Top](#table-of-contents)**

38. ### What are MGET and MSET?

    `MGET key1 key2 ...` retrieves **multiple string values** in one call (missing keys return `nil`). `MSET key1 v1 key2 v2 ...` sets **multiple keys atomically** — all or none.

    ```java
    jedis.mset("user:1:name", "Alice", "user:2:name", "Bob");
    List<String> names = jedis.mget("user:1:name", "user:2:name", "unknown");
    // ["Alice", "Bob", null]
    ```

    **[⬆ Back to Top](#table-of-contents)**

39. ### What is APPEND?

    `APPEND key value` appends `value` to the existing string at `key` (or creates it if absent) and returns the new length. Useful for incremental logging or building strings.

    ```java
    jedis.set("log", "Start");
    jedis.append("log", ": step1");
    jedis.append("log", ": step2");
    jedis.get("log");   // "Start: step1: step2"
    ```

    **[⬆ Back to Top](#table-of-contents)**

40. ### How does INCR work?

    `INCR key` atomically **increments the integer** at `key` by 1. If the key doesn't exist it's created as 0 then incremented; if the value isn't an integer, Redis returns an error. The operation is atomic because commands run sequentially. Related: `INCRBY` (by an integer) and `INCRBYFLOAT` (by a float).

    ```java
    long views = jedis.incr("page:views");      // 1, then 2, then 3 ...
    jedis.incrBy("downloads", 50);
    jedis.incrByFloat("account:balance", 9.99);
    ```

    **[⬆ Back to Top](#table-of-contents)**

41. ### What is INCRBY?

    `INCRBY key increment` increments the integer at `key` by the given amount and returns the new value.

    ```java
    jedis.set("downloads", "100");
    long now = jedis.incrBy("downloads", 50);   // 150
    ```

    **[⬆ Back to Top](#table-of-contents)**

42. ### What is DECR?

    `DECR key` decrements the integer at `key` by 1, working like `INCR` but subtracting. `DECRBY key decrement` subtracts a specified integer.

    ```java
    jedis.set("stock:item1", "10");
    jedis.decr("stock:item1");          // 9
    jedis.decrBy("stock:item1", 3);     // 6
    ```

    **[⬆ Back to Top](#table-of-contents)**

43. ### What is the use of SETNX?

    `SETNX key value` sets `key` only if it **does not already exist**, returning 1 if set and 0 otherwise. It's commonly used for simple locks. Proper locks must also set a TTL (to avoid a dead client holding the lock forever) — use `SET key val NX EX seconds`, or the Redlock algorithm for multi-instance correctness.

    ```java
    // Safe lock acquisition with TTL in one atomic command:
    String ok = jedis.set("lock:resource", token,
                          SetParams.setParams().nx().ex(30));
    if ("OK".equals(ok)) {
        try { /* critical section */ }
        finally { /* release: delete only if token matches, via Lua */ }
    }
    ```

    **[⬆ Back to Top](#table-of-contents)**

44. ### How can Strings be used as counters?

    Strings store numbers, so `INCR`, `INCRBY` and `DECR` implement counters. Because these operations are **atomic**, concurrent increments never lose updates. Counters are used for page views, rate limiting, distributed sequence numbers and unique IDs.

    ```java
    // Rate limiter: count requests per IP per minute
    String key = "rate:ip:127.0.0.1";
    long count = jedis.incr(key);
    if (count == 1) {
        jedis.expire(key, 60);   // start the 60-second window
    }
    boolean limited = count > 100;
    ```

    **[⬆ Back to Top](#table-of-contents)**

45. ### How do you implement atomic counters in Redis?

    Use `INCR`/`INCRBY` — they increment the stored integer as a **single atomic operation** in the event loop, so even with many concurrent clients each increment applies sequentially. For conditional increments or multi-key atomic logic, wrap the operations in a **Lua script** executed via `EVAL`.

    ```java
    // Conditional increment with a cap, done atomically in Lua:
    String lua =
        "local v = tonumber(redis.call('GET', KEYS[1]) or '0') " +
        "if v < tonumber(ARGV[1]) then return redis.call('INCR', KEYS[1]) " +
        "else return v end";
    Object result = jedis.eval(lua, 1, "quota:user:42", "1000");
    ```

    **[⬆ Back to Top](#table-of-contents)**


## Lists, Hashes, Sets & Sorted Sets

46. ### How would you implement a queue using Redis Lists?

    A queue is **FIFO**. Push new items to the right with `RPUSH`, and consume from the left with `LPOP` (or blocking `BLPOP`, which waits for an item). List end operations are O(1).

    ```java
    // Producer
    jedis.rpush("task:queue", "task1");
    jedis.rpush("task:queue", "task2");

    // Consumer (blocks up to 0 = forever until a task arrives)
    List<String> popped = jedis.blpop(0, "task:queue");  // [key, "task1"]
    ```

    **[⬆ Back to Top](#table-of-contents)**

47. ### How would you implement a stack using Redis Lists?

    A stack is **LIFO**. Push with `LPUSH` and pop from the same end with `LPOP`, so the most recently pushed item comes out first.

    ```java
    jedis.lpush("stack", "a");
    jedis.lpush("stack", "b");
    String top = jedis.lpop("stack");   // "b"
    ```

    **[⬆ Back to Top](#table-of-contents)**

48. ### What is BLPOP?

    `BLPOP key [key2 ...] timeout` removes and returns the **first element from the left** of the first non-empty list. If all lists are empty it **blocks** until an element is available or the timeout (seconds) elapses. Use `0` to block indefinitely. Ideal for worker processes waiting on a queue.

    ```java
    List<String> result = jedis.blpop(5, "jobs:high", "jobs:low");
    // checks jobs:high first, then jobs:low; blocks up to 5s
    ```

    **[⬆ Back to Top](#table-of-contents)**

49. ### What is BRPOP?

    `BRPOP` is like `BLPOP` but pops from the **right end** of the list. It blocks until an element is available or the timeout elapses, then returns the key and value. Use it when you push with `LPUSH` and want FIFO order from a right-side consumer.

    **[⬆ Back to Top](#table-of-contents)**

50. ### What are blocking list operations?

    `BLPOP`, `BRPOP` and `BLMOVE`/`BRPOPLPUSH` are **blocking** versions of list pop commands. They block the client connection until a value is available or a timeout expires, letting consumers wait for new tasks without busy-polling — which saves CPU and reduces latency.

    **[⬆ Back to Top](#table-of-contents)**

51. ### Why are Hashes memory efficient?

    Redis stores small hashes using **listpack (formerly ziplist) encoding** — field–value pairs packed in a contiguous memory block with minimal per-entry overhead. This is far more compact than storing each field as a separate top-level key. Once the hash exceeds configured thresholds (`hash-max-listpack-entries`, `hash-max-listpack-value`), Redis converts it to a full hash table. So grouping many small objects into hashes is often more memory-efficient than many individual keys.

    **[⬆ Back to Top](#table-of-contents)**

52. ### What is HSET?

    `HSET key field value [field value ...]` sets one or more fields in a hash, adding new fields or overwriting existing ones. Use `HSETNX` to set a field only if it doesn't exist.

    ```java
    jedis.hset("user:42", "name", "Alice");
    jedis.hset("user:42", Map.of("age", "30", "city", "Delhi"));
    jedis.hsetnx("user:42", "name", "Bob");   // 0 — not changed, field exists
    ```

    **[⬆ Back to Top](#table-of-contents)**

53. ### What is HGETALL?

    `HGETALL key` returns **all fields and values** of the hash as field/value pairs (a `Map` in Java clients). Returns an empty result if the hash doesn't exist. Use with caution on very large hashes since it returns everything at once — prefer `HSCAN` for large hashes.

    ```java
    Map<String, String> user = jedis.hgetAll("user:42");
    ```

    **[⬆ Back to Top](#table-of-contents)**

54. ### What is HMGET?

    `HMGET key field1 field2 ...` returns the values of the **specified fields**; missing fields return `nil` at their positions.

    ```java
    List<String> vals = jedis.hmget("user:42", "name", "age", "unknown");
    // ["Alice", "31", null]
    ```

    **[⬆ Back to Top](#table-of-contents)**

55. ### What is HINCRBY?

    `HINCRBY key field increment` atomically increments the integer value of a hash field (creating it as 0 first if absent). Useful for counters grouped inside an object.

    ```java
    jedis.hincrBy("stats:user:42", "logins", 1);
    jedis.hincrBy("stats:user:42", "points", 50);
    ```

    **[⬆ Back to Top](#table-of-contents)**

56. ### How do Sets ensure uniqueness?

    Sets reject duplicates. When you call `SADD key member`, Redis checks whether the member already exists; if not it's added, otherwise the command returns 0 and nothing changes. Internally sets use a hash table (or `intset` for integers), giving O(1) membership tests and guaranteed uniqueness.

    **[⬆ Back to Top](#table-of-contents)**

57. ### What is SADD?

    `SADD key member [member ...]` adds one or more members to a set and returns the **number of newly added** members (duplicates within the call and existing members are ignored).

    ```java
    long added = jedis.sadd("tags", "java", "python", "java");  // 2
    ```

    **[⬆ Back to Top](#table-of-contents)**

58. ### What is SISMEMBER?

    `SISMEMBER key member` returns 1 if `member` is in the set, 0 otherwise — an O(1) membership check. (`SMISMEMBER` checks multiple members at once.)

    ```java
    boolean isMember = jedis.sismember("post:1:tags", "redis");
    ```

    **[⬆ Back to Top](#table-of-contents)**

59. ### What is SUNION?

    `SUNION key1 key2 ...` returns the **union** — all distinct members across the given sets — without modifying them. `SUNIONSTORE dest ...` stores the result in a destination set.

    ```java
    Set<String> all = jedis.sunion("group:a", "group:b");
    ```

    **[⬆ Back to Top](#table-of-contents)**

60. ### What is SINTER?

    `SINTER key1 key2 ...` returns the **intersection** — members present in every set. `SINTERSTORE dest ...` stores the result. Great for "mutual friends" style queries.

    ```java
    Set<String> mutual = jedis.sinter("friends:alice", "friends:bob");
    ```

    **[⬆ Back to Top](#table-of-contents)**

61. ### What is SDIFF?

    `SDIFF key1 key2 ...` returns the **difference** — members in the first set but not in the others. `SDIFFSTORE dest ...` stores the result. Useful for "people you may know" (friends of friends minus current friends).

    ```java
    Set<String> notYetFriends = jedis.sdiff("suggestions:alice", "friends:alice");
    ```

    **[⬆ Back to Top](#table-of-contents)**

62. ### What is ZADD?

    `ZADD key score member [score member ...]` adds members to a sorted set or updates their scores, returning the number of **new** members added. Options: `NX` (only add), `XX` (only update), `GT`/`LT` (update only if greater/less), `INCR` (increment instead of set).

    ```java
    jedis.zadd("leaderboard", 100, "alice");
    Map<String, Double> scores = Map.of("bob", 200d, "charlie", 150d);
    jedis.zadd("leaderboard", scores);
    ```

    **[⬆ Back to Top](#table-of-contents)**

63. ### What is ZRANGE?

    `ZRANGE key start stop [WITHSCORES]` returns members between the `start` and `stop` **indices** (negative indices count from the end; −1 = last). Add `WITHSCORES` to include scores. Newer syntax `ZRANGE ... BYSCORE` / `BYLEX` retrieves by score or lexicographic range.

    ```java
    List<String> bottom3 = jedis.zrange("leaderboard", 0, 2);          // lowest scores
    List<Tuple> withScores = jedis.zrangeWithScores("leaderboard", 0, -1);
    ```

    **[⬆ Back to Top](#table-of-contents)**

64. ### What is ZRANK?

    `ZRANK key member` returns the **0-based rank** of `member` ordered by ascending score; `ZREVRANK` ranks by descending score. Returns `nil` if the member doesn't exist.

    ```java
    Long rank = jedis.zrevrank("leaderboard", "alice");  // 0 = top player
    ```

    **[⬆ Back to Top](#table-of-contents)**

65. ### What is ZINCRBY?

    `ZINCRBY key increment member` increments a member's score by `increment` (adding the member if absent). This is the workhorse for live leaderboard updates.

    ```java
    jedis.zincrby("leaderboard", 25, "alice");  // alice gains 25 points
    ```

    **[⬆ Back to Top](#table-of-contents)**


## Expiration & TTL

66. ### What is TTL in Redis?

    **TTL (time-to-live)** is the remaining time before a key expires. Redis associates an expiration timestamp with keys. `TTL key` returns the seconds left, `-1` if the key has no expiration, or `-2` if the key doesn't exist. When the TTL hits zero, the key is deleted.

    ```java
    jedis.setex("session:1", 3600, "data");
    long secondsLeft = jedis.ttl("session:1");   // ~3600
    ```

    **[⬆ Back to Top](#table-of-contents)**

67. ### What is the EXPIRE command?

    `EXPIRE key seconds` sets a TTL relative to now; after the time elapses the key is removed automatically. Returns 1 if the TTL was set, 0 if the key doesn't exist.

    ```java
    jedis.set("session:123", "value");
    jedis.expire("session:123", 3600);   // expire in 1 hour
    ```

    **[⬆ Back to Top](#table-of-contents)**

68. ### What is PEXPIRE?

    `PEXPIRE key milliseconds` is like `EXPIRE` but the TTL is in **milliseconds** for sub-second precision. Use `PTTL` to query the remaining time in milliseconds.

    ```java
    jedis.pexpire("flash:sale", 500);   // expire in half a second
    ```

    **[⬆ Back to Top](#table-of-contents)**

69. ### What is the difference between EXPIRE and EXPIREAT?

    `EXPIRE key seconds` sets a TTL **relative to now**. `EXPIREAT key timestamp` sets an **absolute** expiry as a Unix timestamp (seconds since epoch). The millisecond variants are `PEXPIRE` and `PEXPIREAT`.

    ```java
    jedis.expire("a", 60);                          // 60s from now
    jedis.expireAt("b", System.currentTimeMillis()/1000 + 86400); // exact time tomorrow
    ```

    **[⬆ Back to Top](#table-of-contents)**

70. ### What happens when a key expires?

    When a key's TTL reaches zero, Redis deletes it via two mechanisms:

    - **Lazy expiration:** when a client accesses a key, Redis checks if it's expired and, if so, removes it and returns `nil`.
    - **Active expiration:** a background cycle periodically samples keys with TTLs and deletes the expired ones, preventing accumulation.

    Replicas do **not** expire keys on their own — they wait for an explicit `DEL`/`UNLINK` from the primary, ensuring consistency across the replication set.

    **[⬆ Back to Top](#table-of-contents)**

71. ### How does Redis remove expired keys?

    Redis combines **lazy** and **active** expiration. Lazy: an expired key is deleted when next accessed. Active: a background job repeatedly samples a random subset of keys that have TTLs and removes those that expired. Sampling frequency and aggressiveness are tunable via `hz` and related settings, balancing CPU overhead against prompt memory reclamation.

    **[⬆ Back to Top](#table-of-contents)**

72. ### What is lazy expiration?

    **Lazy expiration** means Redis doesn't proactively delete an expired key; it's removed only when a command touches it. If a key expires but is never accessed again, it lingers in memory until some operation references it. This avoids unnecessary work but can leave expired keys occupying memory — which is why active expiration also exists.

    **[⬆ Back to Top](#table-of-contents)**

73. ### What is active expiration?

    **Active expiration** is a background process that periodically scans a small random fraction of keys with TTLs, checks them, and deletes the expired ones. It ensures keys eventually get removed even if never accessed again, preventing memory bloat. It deliberately samples (rather than scanning everything) to keep CPU cost low.

    **[⬆ Back to Top](#table-of-contents)**

74. ### How would you implement OTP storage using Redis?

    An OTP is stored temporarily with a TTL. Use `SETEX` (sets value and TTL atomically) and delete after successful verification:

    ```java
    // Save OTP for user 42, valid for 5 minutes
    jedis.setex("otp:user:42", 300, "123456");

    // Verify
    String stored = jedis.get("otp:user:42");
    if (stored != null && stored.equals(userInput)) {
        jedis.del("otp:user:42");   // single-use
    }
    ```

    **[⬆ Back to Top](#table-of-contents)**

75. ### How would you implement session expiration using Redis?

    Store the session with a TTL and refresh it on each request for a **sliding window**:

    ```java
    // Create a 30-minute session
    jedis.set("session:token123", "{\"userId\":42}",
              SetParams.setParams().ex(1800));

    // On each authenticated request, extend the TTL
    jedis.expire("session:token123", 1800);
    ```

    Use `SETEX`/`PEXPIRE` for finer control. The sliding-window refresh keeps active users logged in while idle sessions expire.

    **[⬆ Back to Top](#table-of-contents)**


## Persistence

76. ### What is Redis persistence?

    Persistence means saving in-memory data to **disk** so it survives a restart or crash. Redis offers two main options — **RDB** (point-in-time snapshots) and **AOF** (append-only log of write commands). You can use either, both, or neither, trading off durability against performance.

    **[⬆ Back to Top](#table-of-contents)**

77. ### What is RDB persistence?

    **RDB (Redis Database)** persistence takes a **snapshot** of the dataset at intervals and writes it to a compact binary file (`dump.rdb`). You configure save points in `redis.conf` (e.g., `save 900 1` = save if ≥1 key changed in 900 seconds). RDB files are small, fast to load and ideal for backups — but any writes after the last snapshot are lost in a crash.

    **[⬆ Back to Top](#table-of-contents)**

78. ### What is AOF persistence?

    **AOF (Append-Only File)** logs **every write command** the server receives. On restart Redis replays the log to rebuild the dataset. You control durability with the `appendfsync` policy (`always`, `everysec`, `no`). AOF gives better durability than RDB since it records every operation, but the file grows over time and needs periodic rewriting to stay compact.

    **[⬆ Back to Top](#table-of-contents)**

79. ### What are the advantages of RDB?

    - **Compact backups:** small files containing a consistent snapshot — perfect for disaster recovery and shipping to remote storage (e.g., S3).
    - **Fast restart:** restoring from RDB is faster than replaying an AOF log.
    - **Low write latency:** the snapshot is written by a forked child using copy-on-write, so the main process keeps serving requests.
    - **Good for periodic backups:** snapshots at chosen intervals.

    **[⬆ Back to Top](#table-of-contents)**

80. ### What are the disadvantages of RDB?

    - **Potential data loss:** writes after the last snapshot but before a crash are lost.
    - **Fork cost:** snapshotting forks the process; under heavy writes, copy-on-write can spike memory usage.
    - **Coarse granularity:** snapshots are scheduled — there's no continuous record of every write.

    **[⬆ Back to Top](#table-of-contents)**

81. ### What are the advantages of AOF?

    - **Better durability:** every write is logged; with `fsync=always` or `everysec`, data loss is minimal.
    - **Append-only and readable:** appends are fast and the log is human-readable for auditing/debugging.
    - **Exact rebuild:** on restart, replaying the log reconstructs the precise state.
    - **AOF rewrite:** periodic compaction collapses redundant commands to keep the file small.

    **[⬆ Back to Top](#table-of-contents)**

82. ### What are the disadvantages of AOF?

    - **Larger files:** logging every operation usually makes AOF bigger than an RDB snapshot.
    - **Slower writes:** depending on `fsync` setting, write latency rises (`always` is safest but slowest; `everysec` is the common compromise).
    - **Rewrite overhead:** background compaction is resource-intensive and uses extra memory while running.

    **[⬆ Back to Top](#table-of-contents)**

83. ### What is AOF rewrite?

    **AOF rewrite** is a background process that produces a **new, minimal AOF** containing only the commands needed to reconstruct the current dataset — e.g., a hundred `INCR`s collapse into a single `SET` with the final value. During the rewrite, new commands are buffered; when the rewrite finishes, the buffer is appended and the file atomically replaces the old one. This keeps the AOF from growing without bound.

    **[⬆ Back to Top](#table-of-contents)**

84. ### What is fsync?

    `fsync` is a system call that flushes data from the OS buffer cache to physical disk. Redis uses it to ensure AOF entries are durably written. The `appendfsync` config controls when: `always` (after every write), `everysec` (once per second) or `no` (let the OS decide). `always` is most durable but slowest; `everysec` balances safety and speed.

    **[⬆ Back to Top](#table-of-contents)**

85. ### What are different fsync policies?

    - **`always`:** `fsync` after every write — highest durability, highest latency.
    - **`everysec`:** `fsync` once per second — at most ~1 second of data loss; the recommended default.
    - **`no`:** the OS flushes whenever it chooses — fastest, but can lose several seconds of data on a crash.

    **[⬆ Back to Top](#table-of-contents)**

86. ### Can Redis use both RDB and AOF together?

    Yes. You can enable **both** RDB and AOF. RDB gives fast restarts and compact backups; AOF gives durability by logging every write. When both are enabled, on restart Redis loads from the **AOF** (the more complete source) by default. Using both is a balanced strategy: AOF for minimal data loss, RDB for quick backups.

    **[⬆ Back to Top](#table-of-contents)**

87. ### What happens during Redis restart?

    On restart Redis checks for an AOF file first. If AOF is enabled and present, it **replays the AOF** to rebuild the dataset. Otherwise it loads the latest **RDB** snapshot. If the AOF is corrupted, Redis can truncate the invalid tail (with `aof-load-truncated`) or be repaired with `redis-check-aof`. Startup time depends on file size — RDB loads faster than replaying a large AOF.

    **[⬆ Back to Top](#table-of-contents)**

88. ### How do you recover data after a crash?

    On restart Redis automatically loads whichever persistence source is enabled (AOF preferred, else RDB). To recover from an **older backup**, stop Redis, replace the current `dump.rdb` or `appendonly.aof` with the backup file (correct permissions), then start Redis. For point-in-time AOF recovery you can carefully truncate the AOF to remove unwanted trailing commands (using `redis-check-aof --fix`).

    **[⬆ Back to Top](#table-of-contents)**

89. ### When would you choose RDB over AOF?

    Choose RDB when:

    - You need **compact backups** that copy quickly.
    - **Write performance** matters (no per-command logging overhead).
    - You can **tolerate some data loss** (changes since the last snapshot).
    - **Fast restart** is important (RDB loads faster than AOF).

    **[⬆ Back to Top](#table-of-contents)**

90. ### When would you choose AOF over RDB?

    Choose AOF when:

    - **Durability is critical** — data loss must be minimal.
    - You want a **complete command history** for auditing.
    - **Writes are frequent** and infrequent snapshots would lose too much.

    In practice, enabling **both** gives durability (AOF) plus quick backups/restarts (RDB).

    **[⬆ Back to Top](#table-of-contents)**


## Replication

91. ### What is Redis replication?

    Replication copies data from a **primary** server to one or more **replicas**. It is **asynchronous** by default — the primary acknowledges writes to clients before replicas receive them. Replication improves read scalability, provides redundancy for high availability, and allows non-blocking backups (run RDB/AOF on a replica).

    **[⬆ Back to Top](#table-of-contents)**

92. ### How does Redis replication work?

    A replica connects to the primary and runs the `PSYNC` protocol. On first connection (or replication-ID mismatch) a **full sync** happens: the primary forks a child to create an RDB snapshot, streams it to the replica, and buffers new writes meanwhile. If a replica reconnects with a matching replication ID and offset, a **partial resync** sends only the missing commands. After syncing, the primary continuously streams write commands, which the replica applies in order.

    **[⬆ Back to Top](#table-of-contents)**

93. ### What is primary-replica architecture?

    A **primary** node handles all writes; **replicas** copy it and serve reads. Replicas are read-only by default (writable with `replica-read-only no`, but discouraged). You can chain replicas (a replica of a replica). This improves read scalability and redundancy. For automatic failover, combine with **Sentinel** or **Cluster**.

    **[⬆ Back to Top](#table-of-contents)**

94. ### Is Redis replication synchronous or asynchronous?

    It is **asynchronous by default** — the primary doesn't wait for replica acknowledgment, minimizing latency. For stronger guarantees, the `WAIT numreplicas timeout` command blocks until the given number of replicas acknowledge the write, providing tunable durability when needed.

    **[⬆ Back to Top](#table-of-contents)**

95. ### What is PSYNC?

    `PSYNC` (partial synchronization) is the replication protocol from Redis 2.8+. A reconnecting replica sends its replication ID and offset; if the primary still has those commands in its **replication backlog**, it sends only the missing ones (partial resync). Otherwise a full resync occurs. PSYNC reduces replication overhead and lets replicas reconnect smoothly after brief disconnects.

    **[⬆ Back to Top](#table-of-contents)**

96. ### What is partial resynchronization?

    When a replica reconnects and its replication ID **matches** the primary's, the primary uses its **backlog buffer** to send only the commands the replica missed — avoiding a full RDB transfer. This drastically cuts bandwidth and recovery time after temporary network blips.

    **[⬆ Back to Top](#table-of-contents)**

97. ### What is full synchronization?

    **Full synchronization** happens on a replica's first connection or when partial resync isn't possible (replication-ID mismatch, or the backlog no longer covers the missed range). The primary forks a child to build an RDB snapshot, sends it to the replica, and buffers new writes to stream afterward. Full sync uses more network and CPU but guarantees the replica gets the complete dataset.

    **[⬆ Back to Top](#table-of-contents)**

98. ### What happens when a replica reconnects?

    The replica sends its replication ID and offset. If the primary still holds the missing data in its backlog, a **partial resync** sends only those commands; otherwise a **full sync** occurs. The replica catches up by applying the backlog or loading the snapshot, then resumes streaming new commands.

    **[⬆ Back to Top](#table-of-contents)**

99. ### How do you monitor replication lag?

    Use `INFO replication` to inspect status — `master_link_status`, `master_last_io_seconds_ago`, and the replica's offset vs the primary's. The `LATENCY LATEST`/`LATENCY HISTORY` commands measure latency. You can also `PING` from the replica and measure round-trip time. Monitoring tools (RedisInsight, Prometheus exporters) alert when lag (offset difference or seconds-behind) crosses a threshold.

    **[⬆ Back to Top](#table-of-contents)**

100. ### What are the benefits of replication?

     - **Read scalability:** replicas serve reads, offloading the primary.
     - **High availability:** on primary failure, a replica can be promoted (via Sentinel/Cluster).
     - **Data safety:** replicas hold extra copies of the data.
     - **Backup support:** run RDB/AOF backups on a replica without impacting the primary.

     **[⬆ Back to Top](#table-of-contents)**


## Redis Sentinel

101. ### What is Redis Sentinel?

     **Sentinel** is a distributed monitoring and failover system for Redis. It runs as separate processes (typically three or more for quorum) and performs four tasks:

     - **Monitoring:** track whether primaries and replicas are up.
     - **Notification:** alert administrators/systems when an instance goes down.
     - **Automatic failover:** if the primary fails, elect a replica and reconfigure the others to follow it.
     - **Configuration provider:** clients query Sentinel to discover the current primary's address.

     **[⬆ Back to Top](#table-of-contents)**

102. ### Why do we need Sentinel?

     A single primary can fail from hardware faults, network issues or crashes. Sentinel provides **high availability** by automatically detecting failures and promoting a replica — avoiding the downtime of manual intervention. Running **multiple** Sentinels also removes the single point of failure: they coordinate via consensus so no one process can wrongly trigger failover.

     **[⬆ Back to Top](#table-of-contents)**

103. ### How does Sentinel detect failures?

     Sentinels continuously `PING` monitored instances and each other. If the primary doesn't respond within `down-after-milliseconds`, a Sentinel marks it **subjectively down (SDOWN)**. If enough Sentinels agree (reaching **quorum**), it's declared **objectively down (ODOWN)**, which triggers failover. Heartbeats and timers reduce false positives from transient blips.

     **[⬆ Back to Top](#table-of-contents)**

104. ### What is quorum in Sentinel?

     **Quorum** is the minimum number of Sentinels that must agree a primary is down before failover begins. For example, with three Sentinels and quorum = 2, at least two must mark the primary down. Quorum prevents a single Sentinel (perhaps isolated by a network partition) from wrongly triggering failover. Note: a separate **majority** of all Sentinels is also required to authorize the promotion.

     **[⬆ Back to Top](#table-of-contents)**

105. ### How does automatic failover work?

     When a primary is declared objectively down, Sentinel:

     1. **Selects a new primary** — the most up-to-date replica (highest replication offset, then configured priority), using a deterministic algorithm to avoid split brain.
     2. **Promotes it** with `REPLICAOF NO ONE`.
     3. **Reconfigures** the remaining replicas to replicate from the new primary.
     4. **Notifies clients** so they can discover the new primary via the Sentinel API.

     **[⬆ Back to Top](#table-of-contents)**

106. ### What happens when the primary fails?

     Sentinels detect the failure, reach agreement, and perform an **automatic failover**: a replica is promoted to primary and begins accepting writes. Clients connected to the old primary get errors and must reconnect — ideally by asking Sentinel for the new primary's address. Well-written client libraries handle this reconnection transparently.

     **[⬆ Back to Top](#table-of-contents)**

107. ### How do clients discover the new primary?

     Clients connect to the **Sentinel** servers and query `SENTINEL get-master-addr-by-name <master-name>` to obtain the current primary's host and port. On `MOVED`/connection errors, they re-query Sentinel and reconnect. Most mature client libraries (Jedis `JedisSentinelPool`, Lettuce) include built-in Sentinel support for automatic discovery and reconnection.

     ```java
     Set<String> sentinels = Set.of("127.0.0.1:26379", "127.0.0.1:26380");
     JedisSentinelPool pool = new JedisSentinelPool("mymaster", sentinels);
     try (Jedis jedis = pool.getResource()) {
         jedis.set("key", "value");   // always routed to the current primary
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

108. ### What is split brain?

     **Split brain** occurs when a network partition causes a replication group to fragment, and **more than one node believes it is the primary**. Each partition may accept writes independently, producing inconsistent data that conflicts when the partition heals. Sentinel mitigates it by requiring **majority consensus** (quorum) before promoting a replica and by reconfiguring only reachable replicas.

     **[⬆ Back to Top](#table-of-contents)**

109. ### How does Sentinel handle split brain scenarios?

     Sentinel prevents split brain by requiring a **majority of Sentinels** to agree before failover. If a partition isolates some Sentinels, they can't reach quorum and won't promote a new primary. The newly chosen primary must also be reachable by a majority. Monotonically increasing **config-epoch** values ensure a single, consistent configuration; when partitions heal, Sentinels reconcile to one primary. (To limit writes to a stale primary, configure `min-replicas-to-write`.)

     **[⬆ Back to Top](#table-of-contents)**

110. ### What are Sentinel limitations?

     - **Quorum sensitivity:** failover needs a majority of Sentinels; too many failures or partitions can block failover even when the primary is truly down.
     - **No sharding:** Sentinel handles failover but doesn't distribute data — use Cluster for that.
     - **Client complexity:** clients must query Sentinels and reconnect (often handled by libraries).
     - **Weak cross-datacenter support:** heartbeat-based detection can produce false positives over high-latency WAN links.

     **[⬆ Back to Top](#table-of-contents)**


## Redis Cluster

111. ### What is Redis Cluster?

     **Redis Cluster** provides horizontal scaling and high availability by **sharding** data across nodes plus automatic failover. The keyspace is divided into **16,384 hash slots**; each key maps to a slot via `CRC16(key) mod 16384`, and each primary node owns a range of slots. Primaries can have replicas that take over on failure. Clients are cluster-aware and follow redirects to the right node.

     **[⬆ Back to Top](#table-of-contents)**

112. ### Why is Redis Cluster needed?

     A single node is limited by one machine's memory and CPU. Redis Cluster **distributes data across many nodes**, increasing capacity and throughput, and provides **built-in high availability** — if a primary fails, one of its replicas is promoted automatically, without Sentinel. Cluster removes single points of failure and supports datasets larger than one server can hold.

     **[⬆ Back to Top](#table-of-contents)**

113. ### What are Redis hash slots?

     Redis Cluster splits the keyspace into **16,384 hash slots**. Each key is assigned to a slot via `CRC16(key) mod 16384`, and each node owns a subset of slots (and thus the keys in them). When data is rebalanced, **entire slots** are reassigned between nodes.

     **[⬆ Back to Top](#table-of-contents)**

114. ### Why are there 16384 hash slots?

     **16,384 (2¹⁴)** is large enough to spread keys evenly across many nodes (up to hundreds) while keeping the per-node slot bitmap small — each node gossips its slot ownership, and 16K bits (2 KB) is cheap to exchange. A power of two also simplifies the modulo/bit operations used to compute slots.

     **[⬆ Back to Top](#table-of-contents)**

115. ### How are keys distributed across cluster nodes?

     For each key, the client computes its slot (`CRC16(key) mod 16384`) and sends the command to the node owning that slot. During setup, slots are evenly divided among primaries. If a client contacts the wrong node, that node replies with a **`MOVED`** (or `ASK`) redirect carrying the correct node's address; the client updates its slot map and retries. Smart clients cache the slot→node map to route directly.

     **[⬆ Back to Top](#table-of-contents)**

116. ### What is key hashing?

     **Key hashing** uses CRC16 to map a key string to a slot number between 0 and 16,383. All keys with the same slot live on the same node. Because CRC16 is deterministic, a given key always maps to the same slot, and the algorithm distributes keys evenly to avoid hot spots.

     **[⬆ Back to Top](#table-of-contents)**

117. ### What is a hash tag in Redis Cluster?

     A **hash tag** forces multiple keys into the same slot by hashing only the substring inside braces `{}`. For example, `user:{42}:name` and `user:{42}:friends` both hash on `42`, so they land on the same node. This enables multi-key operations (transactions, `MSET`, Lua scripts) across related keys in a cluster.

     ```java
     // Both keys map to the same slot -> can be used together atomically
     jedis.set("order:{1001}:status", "PAID");
     jedis.set("order:{1001}:total", "59.90");
     ```

     **[⬆ Back to Top](#table-of-contents)**

118. ### What are MOVED redirects?

     When a client sends a command to a node that **doesn't own the key's slot**, the node replies with a `-MOVED <slot> <host:port>` error indicating the correct node. The client should **update its slot map** and resend the command there. `MOVED` indicates a **permanent** slot assignment. Smart clients handle this transparently and cache the mapping.

     **[⬆ Back to Top](#table-of-contents)**

119. ### What are ASK redirects?

     An `-ASK` reply indicates the slot is **currently being migrated** to another node. The client must send an `ASKING` command to the target node, then resend the original command — this lets in-flight requests succeed during migration. Unlike `MOVED` (a permanent reassignment), `ASK` is a **temporary** redirect for one specific request during slot migration.

     **[⬆ Back to Top](#table-of-contents)**

120. ### How does cluster rebalancing work?

     Rebalancing **moves hash slots** between nodes to even out load or add/remove nodes. Tools: `redis-cli --cluster reshard` (move a specific count of slots) or `redis-cli --cluster rebalance` (auto-balance). Slots migrate gradually — keys are copied from source to target; clients get `ASK` redirects during the move and write to the target via `ASKING`. Once complete, slot ownership updates and `MOVED` is returned thereafter.

     **[⬆ Back to Top](#table-of-contents)**

121. ### What happens if a node fails?

     If a primary fails but its replicas are healthy, the cluster **promotes a replica** to primary via its built-in election (voting among reachable primaries). If a failed primary has **no available replica**, the slots it owned become unavailable, and the cluster reports an error for those slots. The cluster keeps serving as long as every hash slot has at least one reachable primary.

     **[⬆ Back to Top](#table-of-contents)**

122. ### How does Redis Cluster provide high availability?

     Each primary can have one or more **replicas**; on primary failure a replica is promoted automatically. Nodes share status via a **gossip protocol**, and failover uses **voting** among reachable primaries to elect the replacement. For robust HA, provision enough replicas per primary and ensure network partitions don't isolate a majority of primaries (which would halt the cluster).

     **[⬆ Back to Top](#table-of-contents)**

123. ### What are cluster limitations?

     - **Cross-slot multi-key operations:** keys in different slots can't be combined in one command/transaction — use hash tags to co-locate them.
     - **Scripting limits:** Lua scripts can only touch keys in a single slot.
     - **Slot ceiling:** 16,384 slots cap the practical number of primaries (still hundreds).
     - **No native multi-DC:** Cluster targets LAN; high-latency WAN setups need proxies or active-active solutions.

     **[⬆ Back to Top](#table-of-contents)**

124. ### What commands are restricted in a cluster?

     Commands spanning **multiple keys in different slots** are restricted. For example, `MGET key1 key2` works only if both keys hash to the same slot (use hash tags). Administrative commands like `FLUSHALL`, `KEYS` and `SCAN` operate **per node** — they must be run on each node, and `KEYS` is dangerous in production. `CONFIG SET` likewise applies per node. When scripting, all accessed keys must share a slot.

     **[⬆ Back to Top](#table-of-contents)**

125. ### When would you choose Cluster over Sentinel?

     Use **Cluster** when you need **horizontal scalability (sharding)** plus automatic failover — it splits data across nodes and promotes replicas without manual help. Use **Sentinel** when a single primary–replica set fits in memory and you only need **HA/failover**, not sharding. In short: dataset outgrows one server or you need sharding → Cluster; simpler deployment needing only failover → Sentinel.

     **[⬆ Back to Top](#table-of-contents)**


## Transactions & Lua Scripting

126. ### What are Redis transactions?

     A Redis transaction groups multiple commands into a single unit. Commands are **queued** after `MULTI` and executed sequentially when `EXEC` is called. They run **atomically** — no other client can interleave between them. Crucially, there is **no rollback**: if one command fails at runtime, the rest still execute. Transactions provide isolation and atomic execution, but not all-or-nothing failure handling.

     ```java
     Transaction tx = jedis.multi();
     tx.set("a", "1");
     tx.incr("a");
     List<Object> results = tx.exec();   // executed atomically
     ```

     **[⬆ Back to Top](#table-of-contents)**

127. ### What is MULTI?

     `MULTI` marks the **start of a transaction**. After it, subsequent commands are **queued** (Redis replies `QUEUED`) rather than executed, until `EXEC` runs them. `DISCARD` cancels the queued commands.

     **[⬆ Back to Top](#table-of-contents)**

128. ### What is EXEC?

     `EXEC` **executes all queued commands** and returns their results as an array. If any key was being watched (via `WATCH`) and was modified by another client, `EXEC` **aborts** and returns `nil`. Otherwise all commands run sequentially and atomically.

     **[⬆ Back to Top](#table-of-contents)**

129. ### What is DISCARD?

     `DISCARD` **cancels** a transaction started with `MULTI`, throwing away all queued commands and returning the connection to normal mode. It also clears any keys being watched.

     **[⬆ Back to Top](#table-of-contents)**

130. ### What is WATCH?

     `WATCH key [key ...]` enables **optimistic locking** for transactions. It monitors keys; if any watched key changes before `EXEC`, the transaction aborts and `EXEC` returns `nil`. The typical flow is `WATCH` → read → `MULTI` → queue commands → `EXEC`, retrying if it aborts. `UNWATCH` clears all watches.

     ```java
     jedis.watch("inventory:item42");
     int stock = Integer.parseInt(jedis.get("inventory:item42"));
     if (stock > 0) {
         Transaction tx = jedis.multi();
         tx.decr("inventory:item42");
         List<Object> res = tx.exec();   // null if another client changed the key
         if (res == null) { /* retry */ }
     } else {
         jedis.unwatch();
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

131. ### How does optimistic locking work in Redis?

     `WATCH` implements **check-and-set (CAS)**. Redis watches the keys; if another client modifies a watched key before `EXEC`, the transaction aborts (`EXEC` returns `nil`) and the client retries. This guarantees two clients never both succeed on stale data — e.g., two buyers can't purchase the last unit of stock. See the `WATCH` example above; the retry loop is the key part. (For purely server-side atomicity, a Lua script is often simpler.)

     **[⬆ Back to Top](#table-of-contents)**

132. ### Are Redis transactions ACID compliant?

     Redis transactions guarantee **Atomicity** (no other client interleaves) and **Isolation** (sequential execution), but they are **not fully ACID**: there is **no rollback** — if a command fails at runtime, prior commands still apply. **Consistency** depends on your commands, and **Durability** depends on persistence settings (AOF/RDB and `appendfsync`). So treat Redis transactions as atomic batches, not relational ACID transactions.

     **[⬆ Back to Top](#table-of-contents)**

133. ### What happens if a command fails inside a transaction?

     It depends on the error type:

     - **Queuing-time error** (e.g., unknown command or syntax error): Redis flags it, and `EXEC` aborts the whole transaction — nothing runs.
     - **Runtime error** (e.g., wrong type for an otherwise valid command): `EXEC` still runs all queued commands; the failing one returns an error in the results array, and **previously executed commands are not rolled back**.

     The client must inspect the reply array and handle partial effects itself.

     **[⬆ Back to Top](#table-of-contents)**

134. ### What are Redis Lua scripts?

     Redis supports server-side scripting in **Lua** via `EVAL` and `EVALSHA`. A script runs **atomically** — all its commands execute sequentially with no other command interleaving, like a transaction. Scripts can read/write keys, call Redis commands and contain loops/conditionals, reducing network round-trips and enabling complex atomic operations.

     ```java
     // Atomically increment a key by a random number
     String script = "local n = tonumber(ARGV[1]); " +
                     "return redis.call('INCRBY', KEYS[1], n)";
     Object newVal = jedis.eval(script, 1, "counter", "7");
     ```

     **[⬆ Back to Top](#table-of-contents)**

135. ### Why are Lua scripts atomic?

     Redis runs Lua scripts in the **same single-threaded event loop** as all other commands. Once a script starts, **no other command runs until it finishes**, so either all of the script's operations apply or none do (if it errors before executing commands). This lets you implement complex multi-key logic atomically without `MULTI`/`WATCH` — a major reason Lua is used for rate limiters and safe lock release.

     **[⬆ Back to Top](#table-of-contents)**


## Pub/Sub & Streams

136. ### What is Redis Pub/Sub?

     **Pub/Sub** is a messaging paradigm built into Redis. Clients `SUBSCRIBE` to channels (or patterns); others `PUBLISH` messages to channels; subscribers receive them in real time. It decouples senders from receivers for many-to-many communication. Note: classic Pub/Sub messages are **not stored** — if no client is subscribed, the message is discarded (fire-and-forget).

     **[⬆ Back to Top](#table-of-contents)**

137. ### How does Publish/Subscribe work?

     A publisher calls `PUBLISH channel message`. Redis finds all clients subscribed to that channel (via `SUBSCRIBE`) or matching pattern (via `PSUBSCRIBE`) and delivers the message. Subscribers receive messages **in order per channel**, but there's **no persistence or acknowledgment** — delivery is best-effort, so messages sent during a disconnect are lost.

     ```java
     // Subscriber (runs on its own connection/thread)
     jedis.subscribe(new JedisPubSub() {
         @Override public void onMessage(String channel, String message) {
             System.out.println(channel + " -> " + message);
         }
     }, "news");

     // Publisher (separate connection)
     publisher.publish("news", "Breaking news!");
     ```

     **[⬆ Back to Top](#table-of-contents)**

138. ### What is PUBLISH?

     `PUBLISH channel message` sends a message to a channel and returns the **number of clients that received it**. The publisher doesn't receive its own message unless it's also subscribed to that channel.

     **[⬆ Back to Top](#table-of-contents)**

139. ### What is SUBSCRIBE?

     `SUBSCRIBE channel1 [channel2 ...]` subscribes the client to one or more channels, putting the connection into **Pub/Sub mode** where it receives messages. While subscribed, the connection may only issue `SUBSCRIBE`, `UNSUBSCRIBE`, `PSUBSCRIBE`, `PUNSUBSCRIBE`, `PING` and `QUIT` — to run other commands you need a separate connection. (`PSUBSCRIBE` subscribes by glob-style pattern.)

     **[⬆ Back to Top](#table-of-contents)**

140. ### What are the limitations of Pub/Sub?

     - **Volatile messages:** not stored — subscribers offline at publish time miss them.
     - **No acknowledgments:** publishers get no delivery confirmation; failed subscribers lose messages.
     - **Fan-out cost:** many subscribers pressure the server to deliver to all.
     - **No cross-channel ordering:** each channel is ordered individually, not globally.
     - **No backpressure:** a slow subscriber can grow the server-side output buffer.

     For durable, acknowledged messaging, use **Streams** instead.

     **[⬆ Back to Top](#table-of-contents)**

141. ### What are Redis Streams (advanced)?

     Streams are an **append-only log** for log-like workloads. Each entry has an ID (`millisecondsTime-sequence`) and field–value pairs. Unlike Pub/Sub, streams **persist** messages and support range queries, making them durable. Consumers read with `XRANGE`/`XREAD` and acknowledge with `XACK`. **Consumer groups** let multiple consumers split the workload and track pending messages. Ideal for event sourcing, logs and reliable queues.

     **[⬆ Back to Top](#table-of-contents)**

142. ### What is XADD?

     `XADD key [options] ID field value [field value ...]` appends an entry. Use `*` to let the server assign the next ID, or specify one. Options include `MAXLEN` (cap stream length) and `MINID` (trim by ID). It returns the generated ID.

     ```java
     Map<String, String> fields = Map.of("sender", "alice", "text", "Hello world");
     StreamEntryID id = jedis.xadd("messages",
         XAddParams.xAddParams().maxLen(1000), fields);
     ```

     **[⬆ Back to Top](#table-of-contents)**

143. ### What is XRANGE?

     `XRANGE key start end [COUNT n]` returns entries between two IDs (use `-` for the minimum and `+` for the maximum). Great for reading history or paginating.

     ```java
     List<StreamEntry> entries = jedis.xrange("messages",
         (StreamEntryID) null, (StreamEntryID) null, 2);  // first 2 entries
     ```

     **[⬆ Back to Top](#table-of-contents)**

144. ### What is XREAD?

     `XREAD [BLOCK ms] STREAMS key [key2 ...] id [id2 ...]` reads entries with IDs **greater than** those provided. With `BLOCK`, it waits until new entries arrive or the timeout elapses. Using the special ID `$` reads only entries added **after** the call — perfect for tailing a stream.

     ```java
     // Block indefinitely, waiting for new messages after the latest ($)
     Map<String, StreamEntryID> streams = Map.of("messages", StreamEntryID.LAST_ENTRY);
     var result = jedis.xread(XReadParams.xReadParams().block(0), streams);
     ```

     **[⬆ Back to Top](#table-of-contents)**

145. ### What is a Consumer Group?

     **Consumer groups** let multiple consumers cooperatively process a stream. Create one with `XGROUP CREATE`; consumers read with `XREADGROUP`, and **each message goes to only one consumer** in the group. Consumers `XACK` processed messages; `XPENDING` lists unacknowledged ones (enabling retries). This model gives **at-least-once** processing and load distribution.

     ```java
     jedis.xgroupCreate("messages", "workers", new StreamEntryID("0"), true);
     // Each worker reads its share:
     var msgs = jedis.xreadGroup("workers", "worker-1",
         XReadGroupParams.xReadGroupParams().count(10),
         Map.of("messages", StreamEntryID.UNRECEIVED_ENTRY));
     // ... process ...
     jedis.xack("messages", "workers", processedId);
     ```

     **[⬆ Back to Top](#table-of-contents)**


## Caching, Performance & Memory

146. ### What is the cache-aside pattern?

     In the **cache-aside (lazy-loading)** pattern, the application checks the cache first; on a hit it returns the cached value, and on a miss it loads from the primary store, populates the cache with a TTL, and returns the value.

     ```java
     public User getUser(String id) {
         String cached = jedis.get("user:" + id);
         if (cached != null) {
             return deserialize(cached);           // cache hit
         }
         User user = db.queryUser(id);             // cache miss -> load from DB
         jedis.setex("user:" + id, 3600, serialize(user));  // 1-hour TTL
         return user;
     }
     ```

     This keeps the cache populated with only the data that's actually requested and bounds staleness via TTL.

     **[⬆ Back to Top](#table-of-contents)**

147. ### What is cache stampede and how do you prevent it?

     A **cache stampede** (avalanche) happens when many clients request the **same key right after it expires**, all miss the cache, and hammer the database simultaneously. Prevention:

     - **Mutex / single-flight lock:** let only one client rebuild the value (`SET lock NX PX`), while others wait or serve stale data.
     - **Probabilistic early refresh (X-Fetch):** refresh slightly before expiry with a probability that rises as TTL nears, spreading refreshes out.
     - **Staggered TTLs:** add jitter so many keys don't expire at the same instant.

     ```java
     // Single-flight: only the lock winner rebuilds the cache
     String lock = jedis.set("lock:" + key, token,
         SetParams.setParams().nx().px(5000));
     if ("OK".equals(lock)) {
         String data = regenerate();
         jedis.setex(key, 3600, data);
         // release lock with a token-checking Lua script
     } else {
         return jedis.get(key);   // serve stale/old value while another client rebuilds
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

148. ### What is cache penetration and how do you prevent it?

     **Cache penetration** happens when requests repeatedly hit **non-existent keys** (e.g., random/invalid IDs) that always miss the cache and fall through to the database. Prevention:

     - **Cache null results:** store a short-TTL placeholder when the DB returns nothing, so repeats are served from cache.
     - **Bloom filter:** keep an in-memory (or RedisBloom) Bloom filter of known keys; if it says "definitely not present," skip the DB entirely.

     ```java
     User user = db.queryUser(id);
     if (user == null) {
         jedis.setex("user:" + id, 60, "");   // negative cache for 60s
     } else {
         jedis.setex("user:" + id, 3600, serialize(user));
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

149. ### What are Redis eviction policies (LRU, LFU, etc.)?

     When `maxmemory` is reached, Redis evicts keys per the configured policy:

     - **`noeviction`:** reject writes with an error once memory is full.
     - **`allkeys-lru`:** evict the least recently used among all keys.
     - **`volatile-lru`:** least recently used among keys with a TTL.
     - **`allkeys-lfu` / `volatile-lfu`:** least frequently used (all keys / TTL keys).
     - **`allkeys-random` / `volatile-random`:** random eviction.
     - **`volatile-ttl`:** evict keys with the shortest remaining TTL first.

     `allkeys-lru` and `allkeys-lfu` are common for caches; use `volatile-*` to protect non-expiring keys; `noeviction` for a pure datastore where losing data is unacceptable.

     **[⬆ Back to Top](#table-of-contents)**

150. ### How would you troubleshoot a Redis instance with high memory and high latency?

     Work through the likely causes systematically:

     - **Memory:** use `INFO memory`, `MEMORY STATS` and `MEMORY USAGE key` to find large keys; split or compress them, and check for missing TTLs.
     - **Eviction:** review `maxmemory` and `maxmemory-policy`; watch `keyspace_hits`/`misses` and `evicted_keys` in `INFO stats`; tune TTLs or policy.
     - **Slow commands:** `SLOWLOG GET` reveals slow operations; avoid big `KEYS`, large `LRANGE`/`ZRANGE`, or heavy Lua scripts that block the event loop.
     - **Pipelining:** batch commands to cut network round-trips.
     - **Persistence/replication spikes:** AOF rewrites or RDB saves can cause latency — schedule them off-peak or tune `appendfsync`.
     - **CPU/I-O:** `LATENCY LATEST`/`LATENCY DOCTOR` diagnose event-loop stalls; ensure adequate CPU and memory bandwidth.
     - **Network:** measure client↔server latency with `PING` and client metrics.

     Combining memory analysis, slow-command inspection, eviction tuning, persistence scheduling and network checks usually isolates the bottleneck.

     **[⬆ Back to Top](#table-of-contents)**

---

### Disclaimer

The questions provided in this repository are a summary of frequently asked Redis interview questions. There is no guarantee these exact questions will be asked in interviews — the purpose of this list is to help you quickly review key concepts. Contributions are welcome.

Good luck with your interview 😊

---
