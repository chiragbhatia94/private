# Caching

90% times default to cache-aside (read from cache & return, if not found copy from DB and keep in cache with a TTL and then return it) with Redis to increase read performance. Note: cache only the data that’s read faster and not changes too frequently, not everything

Tradeoffs / issues with Cache:

- Invalidation: You can invalidate the cache entry immediately after writes, use short TTLs and accept some staleness, or combine both.
- Cache stampede: You can prevent this with locking (only one request regenerates the entry while the rest wait), early recomputation (refresh entries before they expire), or staggering TTLs so entries don't all expire at once.
- Full cache outage: If Redis goes down entirely, every request hits the database. Defenses here include a small in-process fallback cache, circuit breakers to shed load, or graceful degradation until Redis recovers.

CDN caching: for binaries like images, videos, & JS files served from edge locations closer to user.