# Osquery — Linux Endpoint Visibility & Investigation

## Overview

This project explores **osquery**, an open-source endpoint visibility and data collection framework, to investigate a Linux endpoint using SQL queries.

The lab focuses on collecting system observables, investigating process and network activity, correlating information across multiple tables, and understanding the limitations of snapshot-based monitoring.

It also demonstrates how event-based telemetry through `osqueryd` can help identify short-lived process executions that may not be visible through traditional snapshot queries.
<img width="542" height="503" alt="osquery" src="https://github.com/user-attachments/assets/8ee2cb40-9b37-41b3-aece-a35a2ad8fb54" />


## Environment & Tools

- **Operating System:** Ubuntu 22.04
- **Endpoint Visibility:** osquery 5.24.0
- **Query Language:** SQL
- **Event Collection:** osqueryd
- **Event Publisher:** Linux Audit

## Investigation Activities

### 1. Endpoint Information Collection

Used osquery's relational tables to collect and inspect:

- Operating system and host information
- Local users and account privileges
- Running processes and executable paths
- Listening ports and active network connections
- File metadata and SHA-256 hashes

### 2. Process and Network Investigation

Investigated running processes and network activity using tables such as:

- `processes`
- `listening_ports`
- `process_open_sockets`

Correlated listening ports with their associated processes using SQL joins to obtain additional execution context.

### 3. File Inspection and Integrity

Examined file metadata, ownership, permissions, and modification information.

Calculated SHA-256 hashes to identify file content and support integrity comparisons.

### 4. Controlled Endpoint Investigation

Created a harmless laboratory script and a temporary HTTP server to generate observable endpoint activity.

Used osquery to correlate:

- Process execution and command-line arguments
- Listening network ports
- Executable and script paths
- File metadata and ownership
- SHA-256 file hashes

This investigation demonstrated how combining multiple endpoint observables provides stronger security context than examining individual attributes.

### 5. Snapshot Monitoring vs. Event-Based Collection

Explored the temporal limitations of snapshot-based queries by executing a short-lived command.

The process was no longer visible in the `processes` table after termination, while its resulting file remained observable.

Configured `osqueryd` with Linux Audit event collection and queried the `process_events` table.

The event logs preserved execution details, including:

- Process ID (PID)
- Parent process
- Executable path
- Command line
- User ID (UID)
- Execution timestamp

This demonstrated how event-based telemetry can provide visibility into short-lived process executions that may be missed by periodic snapshots.
<img width="833" height="187" alt="osquery" src="https://github.com/user-attachments/assets/daecbff1-be8a-4f4e-a164-5d77598297e0" />


## Key Takeaways

- Collecting endpoint observables using SQL queries.
- Investigating processes, users, files, and network activity.
- Correlating process and network information for security analysis.
- Using file hashes as an integrity-related observable.
- Understanding the temporal limitations of snapshot-based monitoring.
- Exploring event-based process monitoring with osqueryd and Linux Audit.
- Recognizing the trade-offs of event collection, including processing overhead, storage, retention, and event volume.


## Disclaimer

All activities were performed in a controlled academic laboratory environment. The generated scripts and network services were benign and used exclusively for endpoint visibility and investigation exercises.
