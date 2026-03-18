# Understanding Press Server Types: Bastion, NFS, and Code Server

This document explains the role of specialized server types within the Press application based on a review of the `frappe-bench/apps/press` codebase.

---

## 1. Bastion Server
**Purpose**: Secure SSH Gateway (Jump Host)

*   **Role**: The Bastion Server acts as a single point of entry for SSH traffic into a private network.
*   **Implementation**: In `press/runner.py`, the Ansible runner checks if a target server has a `bastion_host` configured. If it does, it uses the SSH `ProxyCommand` to tunnel all Ansible traffic through the Bastion.
*   **Benefits**: 
    - Reduces the attack surface by only exposing one server to the internet.
    - Allows Press to manage servers in private subnets (e.g., AWS VPCs without public IPs).

---

## 2. NFS Server
**Purpose**: Shared Network Storage & Cluster Synchronization

*   **Role**: The Network File System (NFS) server provides a centralized location for files that must be shared across multiple application nodes.
*   **Implementation**: Managed via the `NFSServer` Doctype and the `nfs_server.yml` playbook. It coordinates with `NFS Volume Attachment` records to map primary server benches to secondary nodes.
*   **Why it is CRITICAL**:
    - **Autoscaling**: In a Press autoscaling setup, the secondary application server doesn't have its own copy of the bench files. Instead, it mounts the primary server's bench directory over NFS.
    - **High Availability**: It ensure that all site files, user uploads (`public/files`), and private data are identical across all servers in a cluster. 
    - **Sync Speed**: Changes made on one server (like a site update or an app install) are instantly available on all other servers without any manual rsync or file copying.
*   **Primary Use Case**: 
    - **Horizontal Scaling**: When a Frappe cluster has multiple application servers for a single site, the NFS server ensures they all see the same codebase and assets.

---

## 3. Code Server
**Purpose**: Browser-based IDE (Development Environment)

*   **Role**: Provides a web-based instance of VS Code (via the `code-server` project) pre-configured for a specific Bench.
*   **Implementation**: Controlled by the `CodeServer` Doctype. It communicates with the Press Agent on the target application server to spin up a Docker container or service running the IDE.
*   **Key Features**:
    - **Isolation**: Each Code Server is typically mapped to a specific Bench.
    - **Accessibility**: Users can click a button in the Press dashboard and start coding in the browser immediately.
    - **Proxy Integration**: Uses the Press Proxy Server to route a subdomain (e.g., `code.yourbench.com`) to the internal port where the IDE is running.

---

## Summary Matrix

| Server Type | Protocol | Primary User | Key Benefit |
| :--- | :--- | :--- | :--- |
| **Bastion** | SSH (Port 22) | Press System / Ansible | Security & Private Networking |
| **NFS** | NFS (Port 2049) | Application Servers | File Consistency across Cluster |
| **Code Server** | HTTP/Websocket | Developers | Zero-setup Cloud Development |
