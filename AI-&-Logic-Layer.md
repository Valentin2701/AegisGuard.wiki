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

#### TrafficPattern

* Web Browsing
* Video Streaming
* File transfer
* Email
* Database
* IoT sensor
* VoIP
* Video conferencing
* Backup
* Gaming
* Cloud sync
* API calls
##### Properties
* protocol
* packet_rate_range
* avg_packet_size
* qos_class
* entropy_range
* description

#### AttackType

* Port scan
* DDoS
* Malware Spread
* ARP Spoofing
* SQL_Injection
* Brute Force
* XSS
* CSRF
* Zero Day

#### AttackServerity

* LOW
* MEDIUM
* HIGH
* CRITICAL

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

#### TCPFlags

Properties:
* syn: bool
* ack: bool
* fin: bool
* rst: bool
* psh: bool
* urg: bool

Methods:
* to_int() - returns the flag in integer representation
* from_int(flag) - returns the TCPFlag from the integer
* syn_ack() - returns a SYN-ACK flag to confirm connection
* syn() - returns a SYN flag to start a connection
* ack() - returns an ACK flag to establish a connection
* fin_ack() - returns a FIN-ACK flag to terminate connection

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

* _generate_flow_id() - uses ips/ports of the source and destination and the protocol used to determine the uniqueness of the flow
* _calculate_entropy(data:str) - calculates Shanon entropy
* create_tcp_connection_syn(source, destination, src_port, dst_port) - creates a SYN packet for establishing TCP connection
* create_tcp_data_packet(flow_id, seq_num, ack_num, payload, psh:bool) - creates a packet following TCP protocol
* create_udp_packet(source, destination, src_port, dst_port, payload) - creates a packet following UDP protocol
* create_icmp_packet(source, destination, icmp_type, code) - creates packet following ICMP protocol
* create_dns_query(source, destination, query) - Creates a request to the DNS
* create_attack_packet(source, destination, attack_type, threat_score) - attack_type = Port scan, DDoS, Brute force, Default
* update_status(new_status, [node_id]) - updates the status of the packet, if node is provided, adds it to the path_taken and makes it current node
* decrement_ttl() - Decreases the ttl of the package. If it reaches 0 - status:Dropped and return True, otherwise False.
* get_transit_time(edge_latency) - uses jitter to calculate the time to delivery
* is_tcp_handshake()
* is_tcp_fin()
* is_tcp_rst()

#### Connection

###### Constructor
* conn_id
* source_id
* destination_id
* source_ip
* dest_ip
* protocol
* source_port
* dest_port
* pattern - Traffic Pattern

##### Properties
* tcp_state
* next_seq
* next_ack
* flow_id
* packets_sent
* bytes_sent
* start_time
* last_activity
* qos_class
* dscp

##### Methods
* _determine_qos_class(pattern) - Uses the pattern to determinethe QoS
* _determine_dscp() - Uses QoS map to determine the DSCP code
* get_flow_id() - returns the current flow_id

#### TrafficGenerator
##### Constructor
* network - The NetworkGraph

##### Properties
* packets - list of all packets in the network
* connections - dictionary {id: Connection}
* active_flows - A set of all active flows ids
* flow_counter - the number of flows in the network
* used_ports - dictionary of type {id: Set(ports:int)}
* traffic_stats - Object with the stats of the current network. Updated periodically. Used for dashboard
* protocol_distribution - calculed distribution of protocols (for dashboard)
* service_ports - a dictionary of type {service: port}

##### Methods
* _allocate_port(node_id) - Use the standard methodology of allocating a port from a client (returns the port)
* create_connection(source_id, destination_id, pattern) - uses pattern to determine protocol, allocates port, take the destination port based on service, create a Connection, add traffic to the edge.
* _generate_tcp_packets(Connection, time_delta) - Generates a TCP packet that should follow, based on the connection (SYN if connection closed, SYN/ACK if connection SYN SENT, data packet if ESTABLISHED, sends a TCP data packet, 1% of time sends FIN packet)
* _generate_udp_packet(Connection, time_delta) - Generates a UDP packet
* generate_packets(time_delta) - Generates packets for all active connections
* _cleanup_old_connections(max_idle_seconds) - clears all connections that stay idle for too long
* get_traffic_stats() - returns the stats of the traffic
* clear() - clears all traffic data

### Traffic generator config
Holds a basic configuration, to match the use of each QoS throughout the day and the basic characteristics for each QoS class

## Attack scenarios

### Classes

#### Attack

##### Constructor
* attack_id
* attack_type
* source_id
* target_id
* intensity

##### Properties
* start_time
* is_active
* detected
* stopped
* packets_sent
* bytes_sent
* damage_caused
* detection_time

##### Methods
* _init_attack_parameters() - sets the attack specific parameters
* generate_packets(time_delta) - generates attack packets
* _create_attack_packet() - invokes the corresponding factory method to create the packet off the current type
* _create_port_scan_packets()
* _create_ddos_packet()
* _create_malware_packet()
* _create_brute_force_packet()
* _create_sql_injection_packet()
* _create_generic_attack_packet()
* _update_attack_state() - runs the attack and calculates the damage it made
* stop() - stops the attack
* to_dict() - returns the attack in dictionary format

#### AttackGenerator

##### Constructor
* network: NetworkGraph

##### Properties
* attacks
* attack_counter
* attack_probabilities
* stats

##### Methods
* generate_random_attack(intensity) - chooses the attack type and generates specific attack
* generate_specific_attack(attack_type, intensity) - chooses a source and destination and creates an Attack
* _select_attack_source(nodes, attack_type) - chooses a compromised node. If none found, then chooses a vulnerable one
* _select_attack_target(nodes, attack_type) - For each attack chooses from the potential targets
* update(time_delta) - runs all attacks. Has a chance to run a random attack
* stop_attack(attack_id) - stops a specific attack
* stop_all_attacks() - stops all attacks
* get_active_attacks()
* get_detected_attacks()
* get_stats()
* clear()

### AttackConfig

#### Properties
* ATTACK_SEVERITY
* ATTACK_PROBABILITIES
* ATTACK_CHARACTERISTICS
* ATTACK_PATTERNS
* DEFENSE_EFFECCTIVENESS

#### Class methods
* get_attack_config(attack_type) - returns the characteristics of the attack type
* get_attack_severity(attack_type) - returns the severity of the attack
* get_attack_probability(attack_type) - returns the probability of the attack occuring
* get_random_attack_type() - chooses an attack randomly based on probability
* get_attack_pattern(pattern_name) - returns predefined attack pattern
* get_defense_effectiveness(attack_type, defense_type)
* generate_attack_intensity(attack_type) - returns the intensity based on the severity
* get_recommended_defenses(attack_type) - returns the defense with most effectiveness for the current attack type

# AI Orchestrator

## Agent coordination

## Strategy decision

## Learning loops

# Data manager

## Logger

## Analytics

## Data storage