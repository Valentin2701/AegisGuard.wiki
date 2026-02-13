# Redis
Redis (Remote Dictionary Server) is an open-source, in-memory data structure store that can be used as a database, cache, and message broker. It's often called a "data structure server" because it supports various data types like strings, hashes, lists, sets, and more.

## Key Characteristics:
* In-Memory Storage: All data is stored in RAM for lightning-fast access
* Persistence: Can save data to disk periodically or with every change
* Data Structures: Supports strings, hashes, lists, sets, sorted sets, etc.
* Pub/Sub: Built-in publish/subscribe messaging system
* Atomic Operations: All operations are atomic, ensuring data consistency
* High Performance: Can handle millions of operations per second

## Redis Architecture
```
┌─────────────────┐     ┌──────────────┐     ┌─────────────────┐
│   Frontend      │────▶│   Flask API  │────▶│     Redis       │
│   (Streamlit)   │◀────│   Backend    │◀────│   (State Store) │
└─────────────────┘     └──────────────┘     └─────────────────┘
        │                       │                      │
        │                       │                      │
        ▼                       ▼                      ▼
┌─────────────────┐     ┌──────────────┐     ┌─────────────────┐
│  WebSocket      │     │  Business    │     │   Persistence   │
│  Real-time      │     │  Logic       │     │   (Optional)    │
└─────────────────┘     └──────────────┘     └─────────────────┘
```

## Data Model

### Key Structure
`aegis:{entity}:{id}:{attribute}`
### Example Keys
```
# Network nodes
aegis:node:node-001:name → "Server-01"
aegis:node:node-001:ip → "192.168.1.1"
aegis:node:node-001:status → "healthy"

# Sets for grouping
aegis:nodes:healthy → [node-001, node-002, ...]
aegis:nodes:compromised → [node-015, node-023]
aegis:nodes:quarantined → [node-007]

# Attacks
aegis:attack:attack-001 → {JSON object}
aegis:attacks:active → [attack-001, attack-002]

# Time-series metrics
aegis:metrics:traffic → sorted set with timestamps
aegis:metrics:threat → sorted set with timestamps

# Agent actions (list)
aegis:agents:actions → list of recent actions
```

## Setup with docker
`docker-compose up -d`