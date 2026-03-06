# Redis Integration

## Overview
We track Redis metrics to ensure cart data caching efficiency and prevent OOM evictions.

## Configuration Details
- **Data Source**: `redis` Elastic Agent integration
- **Hosts**: `tcp://redis-cart:6379`
- **Metrics Collected**: Memory usage, connected clients, keyspace hits/misses, evicted keys.

## Validating
Open Kibana -> Discover. Search for `event.dataset: "redis.info"`. Dashboard `Redis Overview` provides a quick snapshot.
