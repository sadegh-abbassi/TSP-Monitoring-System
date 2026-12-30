# TSP Monitoring System
## System Architecture — Version 2.2.100

### 1. Architecture Overview

TSP Monitoring System uses a three-layer architecture designed to provide centralized monitoring of distributed components in a legacy Air Traffic Management (ATM) environment.

The architecture separates monitoring data collection, health assessment, and graphical presentation.

### 2. High-Level Architecture

```mermaid
flowchart TB
    subgraph L1["Layer 1 - Distributed Monitoring"]
        A1["VISU Workstation Agents"]
        A2["Automation Server Agents"]
        A3["Network and Service Checks"]
        A4["Radar and AFTN Data Checks"]
        A5["Printer Monitoring"]
    end

    subgraph L2["Layer 2 - Central Monitoring Engine"]
        B1["Monitoring Data Collection"]
        B2["Health Assessment"]
        B3["Heartbeat and Availability Checks"]
        B4["Alarm Management"]
        B5["Status Consolidation"]
        B6["Status Snapshot Publication"]
    end

    subgraph L3["Layer 3 - Graphical User Interface"]
        C1["System Overview Dashboard"]
        C2["Component Status Display"]
        C3["Alarm Visualization"]
        C4["Operational Information"]
    end

    A1 --> B1
    A2 --> B1
    A3 --> B1
    A4 --> B1
    A5 --> B1

    B1 --> B2
    B2 --> B3
    B3 --> B4
    B4 --> B5
    B5 --> B6

    B6 --> C1
    C1 --> C2
    C1 --> C3
    C1 --> C4
```

### 3. Layer Responsibilities

#### Layer 1 — Distributed Monitoring

This layer provides monitoring information from designated workstations, automation servers, network interfaces, services, printers, and selected operational data sources.

Its responsibilities include:

- Collecting local system status.
- Checking application and service availability.
- Providing agent responses.
- Monitoring selected data-flow indicators.
- Reporting relevant health information to the central monitoring engine.

#### Layer 2 — Central Monitoring Engine

The central engine is responsible for processing and consolidating monitoring information.

Its main responsibilities include:

- Collecting monitoring results.
- Evaluating operating states.
- Distinguishing application health from operating-system availability.
- Processing heartbeat information.
- Managing alarm conditions and state transitions.
- Publishing consolidated status information.

#### Layer 3 — Graphical User Interface

The GUI presents monitoring information through a centralized dashboard.

Its responsibilities include:

- Displaying component availability.
- Presenting system health information.
- Visualizing active and acknowledged alarms.
- Showing operational status changes.
- Providing a centralized overview of the monitored infrastructure.

### 4. Monitoring Data Flow

The general information flow is as follows:

1. Monitoring agents and checks collect information from designated components.
2. The central engine evaluates the received information.
3. Health states and alarm conditions are updated.
4. Consolidated status information is published.
5. The GUI retrieves and presents the latest available status.

This separation reduces the dependency of graphical operations on individual monitoring checks.

### 5. Design Considerations

The architecture was designed around the following engineering principles:

- Separation of responsibilities.
- Centralized health assessment.
- Distributed data collection.
- Application-level responsiveness monitoring.
- Controlled alarm processing.
- Reduced GUI dependency on external checks.
- Compatibility with legacy Linux infrastructure.
- Efficient operation on resource-constrained hardware.

### 6. Scope and Disclaimer

This diagram represents a high-level logical view of the monitoring platform. It does not disclose internal network topology, production addresses, hostnames, or proprietary implementation details.

TSP Monitoring System is an independent engineering project. It is not an official Thales product and is not endorsed by Thales.
