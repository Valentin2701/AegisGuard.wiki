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