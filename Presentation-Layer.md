# Overview
The Aegis Guard Frontend is a comprehensive Streamlit-based dashboard that provides real-time visualization and control for the AI-orchestrated network security system. It interfaces with the Flask backend API to display network topology, monitor attacks, manage honeypots, and control the simulation.

# Architecture
```
Frontend Architecture
├── Streamlit Dashboard (port 8501)
├── REST API Client → Backend Flask API (port 8000)
├── WebSocket Client → Real-time updates
└── Interactive Visualizations (Plotly)
```
# Key Features

## 1. Network Visualization
* Interactive graph showing all network nodes

* Color-coded nodes based on status:

>  🟢 Green: Healthy nodes
> 
>  🔴 Red: Compromised nodes
> 
>  🟠 Orange: Quarantined nodes
> 
>  🟣 Purple: Honeypots
> 
>  🔵 Blue: Nodes under monitoring
> 
>  🔥 Orange: Nodes under attack

* Connection lines showing network topology

* Hover tooltips with detailed node information

## 2. Real-time Dashboard
* Live metrics cards showing:

> - Total nodes count
> 
> - Active attacks
> 
> - Quarantined nodes
> 
> - Honeypots deployed
> 
> - Current threat level

* Threat level gauge visualization

* Network traffic graphs

* Node status distribution pie chart

## 3. Attack Management
* Inject various attack types:

> * Port Scan
> 
> * DDoS
> 
> * Malware
> 
> * Brute Force
> 
> * Man-in-the-Middle
> 
> * Ransomware

* Select target nodes

* Set attack severity (Low to Critical)

* View active attacks table

* Attack timeline display

## 4. Honeypot System
* Deploy different honeypot types:

> * Low Interaction
> 
> * Medium Interaction
> 
> * High Interaction

* Monitor active honeypots

* Track triggers and caught attacks

* View honeypot deployment strategy

* Remove honeypots when needed

## 5. AI Agent Monitoring
* Real-time agent action feed

* Severity-based highlighting

* Agent decision tracking

* Compromised nodes list

* Quarantine management with release functionality

## 6. Simulation Control
* Start/Pause simulation

* Reset simulation

* Auto-refresh capability

* WebSocket connection status

* Real-time state updates

# User Interface Guide

## Sidebar Controls

The sidebar contains all control panels:

1. Connection Status - Shows API and WebSocket connectivity
2. Simulation Control - Start, pause, and reset buttons
3. Attack Injection - Configure and launch attacks
4. Honeypot Deployment - Deploy new honeypots
5. Settings - Auto-refresh and refresh rate

## Main Dashboard Areas

1. Network Overview - Top metrics row showing key statistics
2. Network Visualization - Interactive graph of all nodes
3. Live Metrics - Threat gauge and traffic graphs
4. Active Attacks - Table of current threats
5. AI Agent Actions - Real-time agent activity feed
6. Compromised & Quarantined Nodes - Lists with release options
7. Honeypot Management - Active honeypots with statistics