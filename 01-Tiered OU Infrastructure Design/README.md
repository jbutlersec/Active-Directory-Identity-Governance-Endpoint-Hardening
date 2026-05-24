# Lab Component: Tiered OU Infrastructure Design

This component of the lab focuses on establishing a clean, enterprise-grade directory layout within the `lakers.local` domain. By abandoning a flat, unmanaged container structure and engineering a **Tiered Organizational Unit (OU) Architecture**, the environment gains strict administrative boundaries, predictable policy inheritance, and protection against operational disruption.

---

## 🎯 Objective & Business Goal

In a production environment, dumping all users, service accounts, and computer endpoints into default containers (like `CN=Users` or `CN=Computers`) introduces major security risks and "GPO pollution." The primary goals of this infrastructure design step are:
* **Enforce Administrative Isolation:** Separate privileged accounts from standard day-to-day corporate identities.
* **Streamline Policy Targeting:** Ensure that endpoint-specific security rules (like screen locks) only hit machine objects, while user settings (like drive mappings) only hit human identities.
* **Operational Resilience:** Safeguard critical structural nodes against accidental administrative modification or deletion.

---

## 🏗️ Architectural Topology

A multi-tier tree structure was deployed beneath a single, top-level anchor container. This keeps the custom enterprise assets isolated from default built-in domain elements.

```text
lakers.local (Domain Root)
└── Lakers-Enterprise (Top-Level Anchor OU - Protected Node)
    ├── Admin-Objects (Privileged Directory Assets)
    │   ├── Admin-Users (Elevated Tier-0/1 Accounts)
    │   └── Admin-Computers (Privileged Administrative Workstations)
    ├── Corp-Objects (Standard Production Corporate Assets)
    │   ├── Corp-Users (Standard Corporate Employees - e.g., Players/Staff)
    │   └── Corp-Groups (Security, Distribution, and Resource Groups)
    └── Resource-Objects (Enterprise Endpoint Resources)
        ├── Workstations (Standard Domain-Joined Client Devices)
        └── Servers (Member Servers & Application Hosts)