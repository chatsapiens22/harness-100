---
name: caching-strategy-selector
description: "A guide to the caching strategy selection matrix (Cache Aside, Write Through, Write Behind, etc.), Redis/Memcached usage, TTL design, and cache invalidation patterns. Use this skill for caching design such as 'caching strategy', 'Redis', 'cache invalidation', 'TTL', 'Cache Aside', 'Write Through', 'CDN caching', 'cache stampede'. It strengthens the caching design capability of optimization-engineer. However, full performance profiling and benchmarking are out of scope for this skill."
---

# Caching Strategy Selector — caching strategy selection guide

A methodology for selecting the right caching strategy and implementing it effectively.

## Caching strategy comparison

### 1. Cache Aside (Lazy Loading)

```
Read:  App → check Cache → miss → query DB → store in Cache → return
Write: App → store in DB → invalidate Cache (delete)
```

| Pros | Cons |
|------|------|
| Most general-purpose | The first request is always a miss |
| DB fallback on cache failure | Read-modify-write race condition |
| Caches only the needed data | A data inconsistency window exists |

### 2. Write Through

```
Write: App → store in Cache → store in DB (synchronous)
Read:  App → check Cache → always a hit
```

| Pros | Cons |
|------|------|
| Read-write consistency | Increased write latency |
| Cache always fresh | Even unused data is cached |

### 3. Write Behind (Write Back)

```
Write: App → store in Cache → store in DB via asynchronous batch
Read:  App → check Cache → always a hit
```

| Pros | Cons |
|------|------|
| Maximizes write performance | Data loss on cache failure |
| Flattens DB load | Complex implementation |

### Strategy selection matrix

| Requirement | Cache Aside | Write Through | Write Behind |
|---------|------------|---------------|-------------|
| Read-heavy | ★★★ | ★★ | ★★ |
| Write-heavy | ★ | ★ | ★★★ |
| Consistency matters | ★★ | ★★★ | ★ |
| Performance matters | ★★ | ★ | ★★★ |
| Simple implementation | ★★★ | ★★ | ★ |
| No data loss allowed | ★★★ | ★★★ | ★ |

## Cache invalidation patterns

### 1. TTL (Time-To-Live)

```python
# TTL configuration guide
CACHE_TTL = {
    "user_profile": 300,      # 5 min — changes infrequently
    "product_list": 60,       # 1 min — medium change frequency
    "stock_count": 10,        # 10 sec — changes often
    "config": 3600,           # 1 hour — almost never changes
    "session": 86400,         # 24 hours — session lifetime
}

# Add jitter (prevent cache stampede)
import random
ttl = base_ttl + random.randint(0, base_ttl // 10)
```

### 2. Event-Based Invalidation

```python
# Event-based invalidation
@event_handler("user.updated")
def invalidate_user_cache(event):
    cache.delete(f"user:{event.user_id}")
    cache.delete(f"user_profile:{event.user_id}")
    # Invalidate related list caches too
    cache.delete("user_list:page:*")
```

### 3. Version-Based

```python
# Invalidate everything at once with a version key
version = cache.get("product_version") or 1
key = f"product_list:v{version}"
# Invalidate: just increment the version
cache.incr("product_version")
```

## Cache problem resolution

### Cache Stampede (Thundering Herd)

```
Problem: when the cache expires, concurrent requests all hit the DB
Resolution:

1. Mutex Lock
   if cache.miss(key):
       if cache.lock(key + ":lock", timeout=5):
           result = db.query()
           cache.set(key, result, ttl)
           cache.unlock(key + ":lock")
       else:
           wait_and_retry()

2. Stale-While-Revalidate
   cache.set(key, data, ttl=300, stale_ttl=600)
   # Return stale data after TTL expiry while refreshing in the background

3. Probabilistic Early Expiry
   delta = ttl * beta * log(random())
   if now() - fetched_at > ttl + delta:
       refresh()
```

### Cache Penetration

```
Problem: repeated requests for a non-existent key → DB access every time
Resolution:
1. Bloom filter: check existence likelihood up front
2. Cache empty results: cache.set(key, NULL, ttl=60)
3. Request validation: block invalid keys up front
```

### Cache Avalanche

```
Problem: a large number of caches expire at once → DB overload
Resolution:
1. TTL spreading: TTL + random jitter
2. Staggered expiry: different TTL by importance
3. Warm-up: preload the cache on deployment
```

## Cache layer design

```
L1: local cache (in-process)
    ├── Capacity: ~100MB
    ├── Speed: ~0.1ms
    └── Suitable for: config, constants, frequent reads

L2: distributed cache (Redis/Memcached)
    ├── Capacity: ~10GB
    ├── Speed: ~1ms
    └── Suitable for: sessions, profiles, lists

L3: CDN cache (CloudFront/Cloudflare)
    ├── Capacity: unlimited
    ├── Speed: ~5ms at the edge
    └── Suitable for: static assets, API responses

L4: browser cache
    ├── Cache-Control: max-age, stale-while-revalidate
    └── ETag / Last-Modified
```

## Redis data structure selection

| Structure | Suitable for | Example |
|------|------|------|
| String | Simple key-value | Session, config, counter |
| Hash | Object fields | User profile |
| List | Recent list | Recently viewed products (LPUSH + LTRIM) |
| Set | Unique set | Online users |
| Sorted Set | Ranking | Leaderboard, trending |
| HyperLogLog | Approximate counting | UV count |
