# Simulation engine

## Simulation configuration

### Enumerations

#### Node types

* Client
* Server
* Router
* Switch
* Firewall
* Honeypot

#### Operating System

* Windows
* Linux
* MacOS
* IOS
* Android
* Custom

#### Packet type

* Data
* Control
* Management
* Attack
* Response
* Routing

#### Packet status

* Created
* Sent
* In transit
* Delivered
* Dropped
* Corrupted
* Queued

#### Direction

* Inbound
* Outbound
* Internal

#### QoS

* Best effort
* Background
* Standard
* Video
* Voice
* Critical
* Network control

#### Protocol

* TCP
* UDP
* ICMP
* HTTP
* HTTPS
* SSH
* FTP
* DNS
* DHCP
* ARP
* BGP
* OSPF
* TLS
* IPSEC
* SMTP
* POP3
* IMAP

### Network configuration

- Basic node templates
- Protocol configuration

#### Topology Presets

* Small office (10/20 nodes)
* University campus (100+ nodes, mostly clients)
* data center (50+ nodes, mostly servers)
* IoT network (mostly clients)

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

#### Network Graph

* graph - networkx graph
* nodes
* edges
* edge_counter
* add_node(node) - adds the node to the graph
* add_edge(edge) - adds the edge to the graph
* remove_node(node_id) - removes the node with the given id with its edges from the graph
* get_node(node_id) - gets the node by its id
* get_edge(source_id, target_id) - gets the edge with the given source and target
* get_edge_by_id(edge_id)
* update_edge_attributes(edge_id, **kwargs) - sets the new values of the attributes passed
* generate_random_node_id
* generate_random_edge_id
* create_small_office_network
* _get_default_node_services(node_type) - returns the default services for the given node type
* _get_value_score - get the importance of a node based on its characteristics
* to_dict
* visualize - creates a simple visualization of the current network instance

## Traffic generation

### Classes

#### Package

* packet_id
* flow_id - the flow this packet belongs to
* source_id
* destination_id
* source_ip
* destination_ip
* source_port
* destination_port
* protocol
* packet_type
* tcp_flags
* sequence_number
* acknowledgement_numer
* window_size
* checksum
* payload
* payload_size
* payload_entropy - calculatd automatically
* direction
* qos_class
* dscp - differentiated service code point
* ecn_marked - Explicit congestion notification
* timestamp
* ttl - time to live
* requires_ack
* status
* current_node
* path_taken
* latency_accumulated
* jitter - variation in latency
* is_encrypted
* encription_strength - int[0, 100]
* is_malicious
* threat_score - float[0, 1]
* vlan_id - VLAN tagging

## Attack scenarios

# AI Orchestrator

## Agent coordination

## Strategy decision

## Learning loops

# Data manager

## Logger

## Analytics

## Data storage