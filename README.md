# Distributed Cache

## Overview

This project explores the design and implementation of a distributed caching system. It focuses on how multiple nodes can share cached data to reduce latency, reduce database load, and improve system scalability.

The goal is to understand how caching works beyond a single machine and what challenges arise when state is shared across a distributed environment.

---

## Problem Statement

Single-node caches improve performance, but they do not scale across multiple service instances. In distributed systems, each node may have its own cache, leading to inconsistency, duplication, and stale data.

This project explores how to design a distributed cache that maintains performance benefits while addressing consistency, eviction, and coordination challenges across nodes.

---

## Learning Objectives

- Understand single-node vs distributed caching models
- Learn cache coherence and consistency challenges
- Explore eviction strategies in distributed systems
- Understand cache invalidation problems at scale
- Learn about hot keys and uneven access patterns
- Explore tradeoffs between consistency, availability, and performance
- Build intuition for shared state in distributed systems

---

## Core Features

### Cache Operations
- Get / Put key-value operations
- Cache hit and miss handling
- TTL-based expiration

### Distribution Model
- Multi-node cache cluster (conceptual or implemented)
- Request routing to cache nodes
- Data partitioning strategies (sharding conceptually)

### Eviction Policies
- LRU (Least Recently Used)
- TTL-based expiration
- Capacity-based eviction strategies

### Consistency Handling
- Cache invalidation strategies
- Stale data mitigation approaches
- Write-through or write-back concepts

---

## Architecture (Conceptual)

### Cache Nodes
- Store subsets of cached data
- Handle read/write requests for assigned keys
- Manage local eviction policies

### Routing Layer
- Determines which cache node stores a given key
- Handles request distribution across cluster

### Backend Store
- Source of truth database
- Used on cache miss or invalidation

### Coordination Layer (Optional Concept)
- Handles replication or consistency strategies
- May track node membership or state

---

## Engineering Considerations

- Consistency vs latency tradeoffs
- Cache invalidation complexity (“hard problem”)
- Hot key pressure and uneven load distribution
- Data replication vs sharding tradeoffs
- Memory constraints across nodes
- Network overhead in distributed environments
- Failure handling and node recovery

---

## Integration Ideas

- Backend services (API response caching layer)
- Rate limiter (shared counters or token buckets)
- Distributed systems (shared state coordination)
- Load testing (cache hit ratio impact on performance)
- Database systems (query result caching layer)
- Monitoring (cache hit/miss ratio and latency tracking)

---

## Status

🟡 Planned
