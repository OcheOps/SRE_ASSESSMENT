# PostgreSQL Integration

## Overview
We integrate PostgreSQL metrics into the Elastic Agent via Fleet mapping to our Database Servers.

## Configuration Details
- **Data Source**: `postgresql` Elastic Agent integration
- **Hosts**: `tcp://localhost:5432`
- **Username / Password**: Application specific credentials configured in the Fleet UI via an agent policy.
- **Metrics Collected**: Cache hits, connections, transactions, deadlocks, tables, locks.

## Validating
Open Kibana -> Discover. Search for `data_stream.dataset: "postgresql.activity"` or `postgresql.database`. Verify connections and cache-hit ratios.
