# Press NFS Architecture: Shared Storage & Scaling

This document explains the architectural role of NFS in a Frappe Press environment, illustrating how it enables multiple servers to operate as a single unified cluster.

## 1. Architectural Overview

In a typical non-scaled setup, a Bench resides on a single server's local disk. When you scale horizontally, all application nodes must see the exact same files (code, config, and user uploads) in real-time. Press uses NFS to create this "Shared Filesystem" layer.

### The Cluster Components
*   **Primary Server**: Acts as the "Storage Source." It hosts the physical bench files and exports them via NFS.
*   **Secondary Server**: Acts as a "Compute Node." It mounts the Primary's storage and runs application processes (gunicorn/rq).
*   **Press Agent**: Orchestrates the mounting, linking, and directory swapping across the nodes.

### Data Flow Diagram
```mermaid
graph TD
    subgraph "NFS Network Layer"
        Primary["Primary App Server (Storage Source)"]
        Secondary["Secondary App Server (Compute Node)"]
    end

    subgraph "Shared FS Logic"
        LocalDisk[("Physical Disk: /home/frappe/benches")]
        Mountpoint["Mount Point: /opt/press/shared"]
    end

    Primary -->|Exports| LocalDisk
    Secondary -->|Mounts| Primary
    Secondary -->|Accesses| Mountpoint
    
    subgraph "Application Context"
        BenchProc1["Frappe Bench (Node A)"]
        BenchProc2["Frappe Bench (Node B)"]
    end

    BenchProc1 -->|Reads/Writes| LocalDisk
    BenchProc2 -->|Reads/Writes via NFS| Mountpoint
```

---

## 2. Practical Example: Scaling Case Study

### Scenario
You have a high-traffic site on `Server-A`. You want to enable **Autoscaling** to handle a surge by adding `Server-B`.

### Step-by-Step Evolution

#### Phase 1: The Local State (Stand-alone)
*   **Server-A**: Contains `/home/frappe/benches/my-bench`.
*   **Server-B**: Empty/IDLE.

#### Phase 2: The Attachment (NFS Linking)
When you trigger "Enable Autoscale" in Press:
1.  **Export**: Server-A configures `/etc/exports` to allow Server-B to read/write to its benches directory.
2.  **Mount**: Server-B runs `mount -t nfs Server-A:/home/frappe/benches /opt/press/shared`.
3.  **The Swap**: Press Agent on Server-A moves (or symlinks) the live bench into the shared path.

#### Phase 3: Synchronized Runtime
*   **Developer Action**: You upgrade an app on Server-A. 
*   **Instant Result**: Because Server-B is looking at the *same physical disk* via NFS, the code upgrade is instantly visible on Server-B with zero sync delay.
*   **User Action**: A user uploads an image. It is saved to the shared disk. Both servers can serve that image immediately because they both see the same file in their local path.

---

## 3. Why NFS is the Preferred Choice here
1.  **Strict Consistency**: Unlike "eventually consistent" S3 or slow `rsync` loops, NFS ensures that if Server A writes a file, Server B sees it *immediately*. This is a requirement for Frappe's asset generation and config management.
2.  **Transparent to Apps**: The application (Frappe/Python) doesn't need to know its files are on a network. To the code, it looks like a standard local directory.
3.  **Low Latency**: Within a private VLAN (the typical setup for Press clusters), NFS performance is near-native for standard web application file access patterns.
