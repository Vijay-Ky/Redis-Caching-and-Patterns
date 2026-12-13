# Redis Caching & Patterns

[![GitHub Stars](https://img.shields.io/github/stars/Vijay-Ky/Redis-Caching-and-Patterns?style=flat-square)](https://github.com/Vijay-Ky/Redis-Caching-and-Patterns/stargazers)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)

> Redis caching patterns & recipes: Cache-Aside, Rate Limiting, Distributed Locks, Pub/Sub, and memory optimization.

## Caching Strategies
- **Cache-Aside (Lazy Loading)**: App checks Redis -> on miss, reads DB -> writes to Redis with TTL.
- **Write-Through**: App writes to Redis & DB synchronously.
- **Mitigating Failures**:
  - **Cache Stampede**: Use mutex/singleflight locks on miss.
  - **Cache Penetration**: Cache null results briefly or use a Bloom Filter.
  - **Cache Avalanche**: Add random jitter to TTLs.

## Distributed Rate Limiter (Sliding Window)
- Use Redis ZSET (ZREMRANGEBYSCORE + ZCARD + ZADD + EXPIRE) inside an atomic Lua script.
