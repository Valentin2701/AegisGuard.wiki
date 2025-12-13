# Simulation engine

## Network Simulation

### Classes

#### Network Node

* id: str
* name: str - name of the device
* node_type: str(enum) - the type of the device
* os: str(enum) - the OS of the device
* ip_address: str - the ip
* mac_address: str - the mac
* security_level: int - based on its characteristics
* is_comprmised: bool
* is_quarantined: bool
* services: List(str) - the services running on the device
* cpu_usage: float - in precentage
* memory_usage: float - in precentage
* bandwith_used: float - in Mbps
* value_score: int - measure of importance from 1 to 10
* to_dict(self) - converts the given instance into a dictionary
* from_dict(self) - creates an instance of the class from a dictionary

#### Network Edge

* id: str
* source_id: str
* target_id: str
* bandwidth: float - Mbps
* latency: float - ms
* supported_protocols: list(enum(str)) - the protocols supported between these two nodes
* current_protocol: str - the protocol used
* encryption_level: int - based on characteristics
* is_monitored: bool
* traffic_volume: float - Mbps used
* packet_count: int
* error_rate: float - how often an error emerges in the connection
* get_security_score(self): float - calculates the security score based on the protocol used and the level of encryption
* to_dict - converts the instance into a dictionary

## Traffic generation

## Attack scenarios

# AI Orchestrator

## Agent coordination

## Strategy decision

## Learning loops

# Data manager

## Logger

## Analytics

## Data storage