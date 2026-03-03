# Cost-Aware Infrastructure Toolkit

Patterns for migrating and scaling distributed systems without blowing your budget or taking downtime.

Built from running backend systems doing:
- ~300K concurrent users
- 40M pageviews/day

## What's Here

Real patterns I've used to migrate databases, cut costs, and handle traffic spikes without outages. No fluff.

## Zero-Downtime Migrations

Used this for Postgres, MySQL, MongoDB, Redis migrations. Also works for infrastructure changes like switching instance types or moving to ARM.

### How It Works

**Shadow Traffic**
- Mirror all traffic to the new system
- Don't serve from it yet
- Watch for inconsistencies in logs
- Compare latency and error rates

You're looking for surprises. Found a bunch upgrading Redis. 

**Dual Write**
- Write to both old and new
- Read from old only
- Run background jobs to check drift

Caught a missing index this way. New DB was 10x slower on a query we thought would be fine.

**Check Everything**
- Row counts
- Checksums on random samples
- p95/p99 latency deltas
- Error rate SLOs

If any of these blow up, you stop.

**Gradual Cutover**
- Route 1% traffic to new system
- Watch error rates like a hawk
- Bump to 5%, 10%, 25%, 50%, 100%
- Keep a kill switch ready

We've rolled back twice early on. Better than a full outage.

**Rollback Plan**
- Keep writes compatible with old system
- Don't delete old infra until 2 weeks after 100%
- Test the rollback path before you start

Rolled back a RDS upgrade migration. Glad we could.

## Cost-Aware Scaling

### Instance Optimization

Moved to Graviton (ARM) and saved 30% on compute. Watch for:
- Libraries that don't have ARM builds
- Docker images that are x86 only
- Slight performance differences in crypto/hashing

Vertical scaling is cheaper until you hit the instance size wall. Then go horizontal.

### Caching Strategy

Added Redis for hot queries. Rules:
- Cache at read-through layer, not randomly
- TTL based on data freshness needs, not vibes
- Partition cache keys by shard (learned this the hard way with hot keys)

Cut database load by 95% in a major App and latency from 45ms to 8ms on key endpoints.

### CDN + Edge

CloudFront caching for public API responses. Cached 97% of GET requests at edge.
- Set proper cache headers (we forgot this initially, zero hit rate)
- WAF rules to block bad traffic before it hits origin
- Rate limiting per IP tier, and other criterieas. 

## Handling Traffic Spikes

**What Broke:**
- Load on DB
- Cache couldn't keep up with write invalidations
- API servers hitting connection pool limits

**What We Did:**
- Queue-based fanout for writes (stopped write amplification)
- Circuit breaker on slow downstream calls
- Read from replicas wherever possible (eventual consistency is fine here)

Now we can handle 10x that spike.

## Backpressure & Reliability

- Rate limiting at API gateway/CDN + WAF
- Circuit breakers on all external service calls 
- Request timeouts with context propagation (xs hard limit)
- Graceful degradation (turn off non-critical features under load)

## Architecture

```
User
  ↓
CloudFront (CDN)
  ↓
WAF / Rate Limiting
  ↓
API Gateway (Kong)
  ↓
Go Services (k8s)
  ↓
Redis (cache)
  ↓
Postgres Primary
  ↓
Read Replicas
```

## Principles

- Optimize for p99, not average (p99 = 200ms matters, avg = 50ms doesn't)
- Index for your queries, not textbook patterns
- Traffic is never evenly distributed (design for skew)
- Every infra change should have a projected cost delta
- Rollout gradually or suffer

## What's Coming

- Go code for migration
- Scripts for automated drift detection
- Grafana dashboards for SLO monitoring
- Terraform modules for controlled cutover

## Status

Early draft. Adding more as I clean up internal patterns.

Pull requests welcome if you've hit similar problems and have better solutions.
