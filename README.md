## TSP Monitoring System v2.2.100
![TSP Monitoring System Dashboard](dashboard-overview.png)
#### Independent Monitoring Platform for Legacy Air Traffic Management Systems

### Overview

TSP Monitoring System is an independent Linux-based monitoring application developed to improve operational visibility, system health monitoring, and fault detection in a legacy Air Traffic Management (ATM) environment.

The system was designed to complement the Thales EUROCAT-C ATM automation platform without modifying its original application code.

It was successfully tested in the ATM environment of Mehrabad International Airport and received positive feedback during evaluation.

A key engineering objective was to provide effective monitoring capabilities while maintaining compatibility with existing legacy hardware and software.

### System Architecture

The application follows a three-layer architecture:

Graphical User Interface (GUI): Displays system status, alarms, and monitoring information.

Central Monitoring Engine: Collects and consolidates monitoring results and manages system-wide status.

Distributed Node Agents: Perform monitoring tasks on designated nodes and report their status to the central engine.

### Monitoring Capabilities

The implemented monitoring functions cover four main areas:

VISU Nodes: Monitoring of controller working positions.

Servers: Monitoring of eight server and infrastructure blocks.

Network and Services: Monitoring of network interfaces, connectivity, and essential services.

Strip Printers: Monitoring of printer availability and operational status.

#### Additional monitoring functions include:

Radar data reception and quality-related monitoring.

AFTN message-flow quality monitoring.

Recording-related service monitoring.

System alarm management.

Monitoring engine status and data freshness.

Engineering Highlights

Separate assessment of application-level and operating-system-level health.

Application heartbeat verification.

Distributed monitoring architecture.

Centralized status aggregation.

Alarm lifecycle management, including acknowledgement and recovery.

Non-blocking external checks with timeout handling.

Monitoring snapshot freshness validation.

Resource-conscious GUI updates and monitoring operations.

### Legacy Platform Compatibility

#### The application was developed for an existing 32-bit Linux environment based on:

RHEL3-compatible Linux platform.

Linux 2.4 kernel.

GCC 3.2.3.

GTK+ 2.2.4.

Compatibility with existing legacy hardware was a core design requirement.

CPU utilization was evaluated, and optimization work was performed to reduce monitoring overhead on the older hardware.

### Implementation Status

Version 2.2.100 includes the operational monitoring functions described above.

Some advanced diagnostic and analytical modules, including AFTN Analysis, Environment Analysis, Log Analyzer, Record Analysis, and Prediction, are not operational features of this release.

### Development and Engineering Contribution

The project involved system analysis, architecture design, integration, troubleshooting, testing, and operational validation.

AI-assisted development tools supported parts of the implementation. System design decisions, integration direction, testing, and validation were guided by the project developer.

### Project Scope and Disclaimer

TSP Monitoring System is an independent engineering project. It is not an official Thales product and is not endorsed by Thales.

This repository presents the project as an engineering case study demonstrating Linux system integration, distributed monitoring, legacy-platform compatibility, and ATM infrastructure monitoring.

No proprietary source code, confidential configuration, or sensitive operational network information is included in this repository.

Project: TSP Monitoring System
Version: 2.2.100
Domain: Air Traffic Management | Linux Systems | Distributed Monitoring | System Integration
## Documentation

Detailed technical documentation is available in the following files:

| Document | Description |
|---|---|
| [Technical Overview](docs/PROJECT_TECHNICAL_OVERVIEW.md) | Project overview, monitoring capabilities, health assessment, and legacy compatibility |
| [System Architecture](docs/architecture.md) | High-level architecture and monitoring data flow |
| [Test Summary](docs/test-summary.md) | Testing scope and operational validation |
| [Engineering Contributions](docs/engineering-contributions.md) | Engineering responsibilities and technical skills |

## Project Status

**Release:** v2.2.100

**Project Type:** Independent ATM Monitoring Platform

**Target Environment:** Legacy 32-bit Linux / RHEL3-compatible systems

**Documentation:** Available

**Source Code:** Not publicly included in this repository.
