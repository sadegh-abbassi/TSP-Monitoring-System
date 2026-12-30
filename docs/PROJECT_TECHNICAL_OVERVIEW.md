# TSP Monitoring System
## Technical Overview — Version 2.2.100

### 1. Project Overview

TSP Monitoring System is an independent Linux-based monitoring platform developed for legacy Air Traffic Management (ATM) environments.

The system was designed to improve operational visibility, monitor the health of automation infrastructure, detect service interruptions, and provide centralized status information without modifying the original EUROCAT-C application code.

The platform was developed and tested in an operational ATM environment at Mehrabad International Airport.

It is an independent engineering project and is not an official Thales product.

### 2. System Architecture

The monitoring platform follows a three-layer architecture:

1. **Graphical User Interface (GUI)**  
   Displays system status, monitoring results, alarms, and operational information through a centralized dashboard.

2. **Central Monitoring Engine**  
   Collects and evaluates monitoring information, manages system states, processes alarms, and publishes consolidated status data.

3. **Distributed Monitoring Agents**  
   Run on designated systems and provide information about local system health and application responsiveness.

This architecture separates data collection, monitoring logic, and visualization, making the platform easier to maintain and extend.

### 3. Monitoring Coverage

The dashboard organizes monitoring functions into several operational groups.

#### 3.1 VISU Nodes

Monitoring of nine controller and visualization workstations, including their availability and operational status.

#### 3.2 Automation Servers

Monitoring of eight major server components:

- REC1
- REC2
- FDP1
- FDP2
- RDP1
- RDP2
- BRFP
- TIME SERVER

#### 3.3 Network and System Services

Monitoring of selected network interfaces, connectivity paths, and supporting system services.

#### 3.4 Strip Printers

Monitoring of six operational strip printers:

- APPA
- APPD
- DCTR
- TWR
- GND
- VFR

#### 3.5 Radar Data Quality

Monitoring of radar data reception and data freshness to help identify interruptions or abnormal reception conditions.

#### 3.6 AFTN Quality

Monitoring of selected AFTN message-flow indicators, including changes in incoming and outgoing data activity.

#### 3.7 Recording and Supporting Services

Monitoring of recording-related components and selected supporting services.

### 4. Health Assessment Model

The platform uses separate application-level and operating-system-level health assessments.

This distinction is important because a computer may remain reachable even when its application is no longer functioning correctly.

The monitoring logic considers several types of evidence, including:

- Host reachability.
- Process availability.
- Application heartbeat.
- Monitoring-agent response.
- Service responsiveness.
- Data freshness.

The system uses operational states such as:

- **UP:** The monitored component is responding normally.
- **SUSPECTED:** Abnormal or incomplete responses have been detected.
- **DOWN:** The monitored component is considered unavailable.
- **UNKNOWN:** A reliable health assessment cannot currently be established.

The separation of application and operating-system health helps identify faults more accurately than basic network reachability checks alone.

### 5. Heartbeat and Communication Monitoring

Application heartbeat monitoring is used to distinguish between a running process and a responsive application.

A process may still exist while its internal operations are blocked or unresponsive. Heartbeat verification provides an additional indication of application-level health.

The monitoring architecture also uses communication checks and agent responses to evaluate the availability of remote components.

### 6. Monitoring Engine and Data Handling

The central monitoring engine is responsible for:

- Collecting monitoring results.
- Evaluating component states.
- Detecting state transitions.
- Managing alarm conditions.
- Publishing consolidated monitoring information.
- Recording relevant operational events.

The engine and GUI operate independently, allowing the monitoring interface to display the latest available status without performing every external check itself.

Status publication and freshness validation help the GUI distinguish current monitoring information from outdated data.

### 7. Alarm Management

The alarm subsystem provides centralized visibility of detected abnormal conditions.

Its main functions include:

- Alarm generation based on monitored state changes.
- Alarm acknowledgement.
- Recovery-state monitoring.
- Event timestamps.
- Alarm status visualization.

The alarm lifecycle distinguishes between an active fault and an acknowledged alarm.

Acknowledgement does not mean that the underlying fault has been resolved. Recovery must be detected separately.

### 8. Reliability and Resource Management

The platform was designed for an environment with limited computing resources.

Several engineering considerations were incorporated:

- Non-blocking execution of external monitoring operations.
- Timeout handling for communication checks.
- Controlled handling of monitoring processes.
- Separation of monitoring operations from GUI updates.
- Status caching and controlled refresh intervals.
- Detection of outdated monitoring snapshots.
- Optimization of GUI refresh and redraw operations.

CPU utilization was evaluated during development, and resource-consumption optimization was performed for the target legacy environment.

### 9. Legacy Platform Compatibility

The application was developed for an existing 32-bit Linux environment based on:

- Red Hat Enterprise Linux 3-compatible platform.
- Linux 2.4 kernel series.
- GCC 3.2.3.
- GTK+ 2.2.4.
- Legacy hardware with limited processing and memory resources.

Compatibility with this environment was an important engineering requirement.

The project demonstrates how monitoring capabilities can be added to an established automation infrastructure without requiring a complete operating-system or hardware upgrade.

### 10. Implementation Status

Version 2.2.100 provides the core monitoring dashboard and operational monitoring functions described in this document.

Some additional diagnostic and analysis modules, including the following, are not operational features of this release:

- AFTN Analysis
- Environment Analysis
- Log Analyzer
- Record Analysis
- Prediction

These items represent separate development areas and should not be interpreted as fully implemented capabilities of version 2.2.100.

### 11. Engineering Contribution

The project involved system architecture design, monitoring logic definition, integration, troubleshooting, testing, and operational validation.

AI-assisted development tools were used during parts of the implementation process. Engineering decisions, system-level requirements, integration direction, testing, and validation were guided by the project developer.

### 12. Project Scope and Disclaimer

TSP Monitoring System is an independent monitoring solution developed to complement an existing ATM automation environment.

It is not an official product of Thales and is not endorsed by Thales.

This public repository is intended to demonstrate engineering concepts, system architecture, monitoring methods, and development experience.

No proprietary source code, confidential configuration files, internal network addressing, or sensitive operational information is included in this documentation.
