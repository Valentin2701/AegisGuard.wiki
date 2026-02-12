# Aegis Guard API Documentation

## Base URL
`http://localhost:8000/api/v1`

## Network Endpoints
| Method | Endpoint | Description |
|--------|---------|-------------|
| GET | `/network/status` | Get overall network status |
| GET | `/network/nodes` | Get all network nodes |
| GET | `/network/nodes/{node_id}` | Get specific node |
| GET | `/network/nodes/status/{status}` | Get nodes by status |
| GET | `/network/topology` | Get network topology |

## Attack Endpoints
| Method | Endpoint | Description |
|--------|---------|-------------|
| GET | `/attacks` | Get active attacks |
| GET | `/attacks/{attack_id}` | Get specific attack |
| POST | `/attacks/inject` | Inject new attack |
| POST | `/attacks/{attack_id}/mitigate` | Mitigate attack |
| GET | `/attacks/history` | Get attack history |

## Agent Endpoints
| Method | Endpoint | Description |
|--------|---------|-------------|
| GET | `/agents` | Get all AI agents |
| GET | `/agents/actions` | Get agent actions |
| GET | `/agents/{agent_id}` | Get specific agent |
| GET | `/agents/{agent_id}/decisions` | Get agent decisions |

## Honeypot Endpoints
| Method | Endpoint | Description |
|--------|---------|-------------|
| GET | `/honeypots` | Get all honeypots |
| POST | `/honeypots/deploy` | Deploy new honeypot |
| POST | `/honeypots/{honeypot_id}/trigger` | Record honeypot trigger |
| DELETE | `/honeypots/{honeypot_id}` | Remove honeypot |
| GET | `/honeypots/strategy` | Get honeypot strategy |
| PUT | `/honeypots/strategy` | Update honeypot strategy |

## Quarantine Endpoints
| Method | Endpoint | Description |
|--------|---------|-------------|
| GET | `/quarantine` | Get quarantined nodes |
| POST | `/quarantine/{node_id}` | Quarantine node |
| DELETE | `/quarantine/{node_id}` | Release node |
| GET | `/quarantine/logs` | Get quarantine logs |

## Metrics Endpoints
| Method | Endpoint | Description |
|--------|---------|-------------|
| GET | `/metrics` | Get current metrics |
| GET | `/metrics/history` | Get historical metrics |
| GET | `/metrics/traffic` | Get traffic metrics |
| GET | `/metrics/threats` | Get threat metrics |
| GET | `/metrics/performance` | Get performance metrics |

## Simulation Endpoints
| Method | Endpoint | Description |
|--------|---------|-------------|
| POST | `/simulation/control` | Control simulation |
| GET | `/simulation/state` | Get simulation state |
| GET | `/simulation/config` | Get configuration |
| PUT | `/simulation/config` | Update configuration |
| POST | `/simulation/seed` | Seed simulation |

## WebSocket Events
| Event | Direction | Description |
|-------|-----------|-------------|
| `connect` | Client → Server | Client connection |
| `disconnect` | Client → Server | Client disconnection |
| `request_update` | Client → Server | Request real-time update |
| `simulation_update` | Server → Client | Simulation state update |
| `simulation_state_change` | Server → Client | State change notification |