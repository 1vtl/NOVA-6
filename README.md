# NOVA-6

Personal lab for hands-on IT, networking, and cybersecurity fundamentals.

## Goals

Open-ended for now. Objectives and tools are added as I pick up new topics.

## Setup

- **Main PC** — Workstation for managing lab devices via SSH and the Proxmox web UI.
- **Attack laptop** — Dedicated machine for running security tests against VMs on the VM host.

### Proxmox Cluster

- **Management node (Laptop)** — Primary node for cluster administration.
- **VM host (PC)** — Runs virtual machines for testing.
- **Storage node (PC)** — Holds backups for important files.


## Cluster Topology & Hardware
```text
                +---------------------------+
                |          Main PC          |
                |    Control Workstation    |
                |      (SSH / Web UI)       |
                +-------------+-------------+
                              |
                    +---------+---------+
                    |  Ethernet Switch  |
                    +---------+---------+
                              |
              +---------------+---------------+
              |                               |
+-------------v--------------+      +---------v----------+
|  Proxmox VE Cluster        |      |    ASUS Laptop     |
|  (24 GB -> 48 GB planned)  |      |  Standalone Host   |
|                            |      |   (Non-Cluster)    |
|  +----------------------+  |      |                    |
|  | ThinkPad T14         |  |      | Attack Node        |
|  | Head & Primary VMs   |  |      | 8 GB RAM, GTX 1050 |
|  | 16 GB RAM            |  |      +--------------------+
|  +----------------------+  |
|                            |
|  +----------------------+  |
|  | OptiPlex 3010 SFF    |  |
|  | Quorum & VM Testing  |  |
|  | 4 GB -> 16 GB RAM    |  |
|  +----------------------+  |
|                            |
|  +----------------------+  |
|  | Desktop PC (2 TB)    |  |
|  | Storage & Backups    |  |
|  | 4 GB -> 16 GB RAM    |  |
|  +----------------------+  |
+----------------------------+
```

NOVA-6 runs a 3-node Proxmox VE cluster (for now) managed from a separate
workstation. 
An isolated attack laptop sits outside the cluster for security testing.

Currently, the cluster totals 24 GB of RAM across three nodes. Planned
desktop memory upgrades will bring total cluster memory to 48 GB,
standardizing every node at 16 GB.

### Cluster Nodes

**ThinkPad T14** acts as the head node and primary VM host. It runs
16 GB of RAM across one populated slot, with no upgrade planned.

**Dell OptiPlex 3010 SFF** serves as the quorum and VM testing node.
It uses an LGA 1155 platform with a 2nd-gen Intel Core i5 and holds
4 GB of RAM, planned for an upgrade to 16 GB.

**Desktop PC (2 TB)** handles storage and backup duties. It uses an
LGA 1155 DDR3 platform with 2 TB of storage and holds 4 GB of RAM,
also planned for an upgrade to 16 GB.

**ASUS Laptop** stays outside the cluster as a standalone attack host,
equipped with an NVIDIA GTX 1050 and 8 GB of RAM.

**Main PC** serves as the control workstation for SSH and Proxmox Web
UI access, running a Debian 13 and Windows 11 dual-boot setup.

### Dell OptiPlex 3010 SFF Specifications

Baseline specifications for the OptiPlex 3010 SFF node (exact CPU SKU
and motherboard revision remain pending verification):

- Regulatory model: `D04S` (`D04S001`)
- Motherboard: Dell `T10XW` / `0T10XW` (Intel H61 Express, LGA 1155)
- CPU: 2nd-gen Intel Core i5 (exact SKU pending BIOS `F2` check)
- Memory: 2x 240-pin DDR3 DIMM slots, non-ECC unbuffered,
  1333/1600 MHz
  - OEM manual specifies 8 GB max (16 GB via 2x8 GB in practice)
- Expansion: 1x PCIe 2.0 x16 and 1x PCIe 2.0 x1 (low-profile only)
- Storage: 2x SATA ports
- I/O: HDMI 1.2, VGA, RJ-45 Gigabit Ethernet, 8x USB 2.0
- Power: 240 W SFF PSU

### Planned Upgrades

Both desktop nodes are slated to move from 4 GB to 16 GB to remove
memory bottlenecks and balance workloads across the three cluster
nodes:

- Memory kits (2x): TEAMGROUP Elite DDR3 16 GB (2x8 GB), 1600 MHz,
  CL11, 1.5 V, 240-pin non-ECC unbuffered desktop UDIMM
  (`TED316G1600C11DC01`)
  - Target nodes: Dell OptiPlex 3010 SFF and Desktop PC (2 TB)
  - Note: order the desktop UDIMM variant, not SO-DIMM (`-S01`)
- Pending verification: record exact CPU SKUs for both LGA 1155
  desktops via BIOS (`F2`) or `lscpu`, plus the motherboard `DP/N`.
