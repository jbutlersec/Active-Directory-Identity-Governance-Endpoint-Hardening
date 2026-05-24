# Lab Component: Endpoint Security Hardening (`WS-Computer-Hardening`)

This component of the lab focuses on lowering the internal attack surface of the `lakers.local` network by deploying strict, automated endpoint baselines to domain-joined workstations. By applying session limits and modifying local administrative structures via Group Policy, the environment forces client machines into compliance with modern corporate security frameworks.

---

## 🎯 Objective & Business Goal

Standard desktop operating systems are inherently vulnerable to lateral movement, unauthorized physical credential harvesting, and persistent insider risks when left unmanaged. The primary goals of this hardening phase are:
* **Enforce the Principle of Least Privilege (PoLP):** Revoke standard corporate user accounts from possessing local administrator tokens, stopping unauthorized application installations and system modifications.
* **Mitigate Physical Exposure Risks:** Implement session management controls that automatically lock an abandoned machine, preventing unauthorized walkthrough access.
* **Mitigate Lateral Movement Windows:** Restrict elevated local administrative group access exclusively to authorized centralized domain security teams.

---

## 🏗️ Architectural Placement & Scope

To target client machines without impacting backend domain infrastructure or server resources, the `WS-Computer-Hardening` Group Policy Object (GPO) is linked tightly to the **Workstations leaf OU**.

Because Active Directory processes policies dynamically based on object type and path location, this targeting model guarantees that aggressive endpoint constraints execute seamlessly on Windows client devices while ignoring domain controller systems entirely.

```text
lakers.local (Domain Root)
└── Lakers-Enterprise (Top-Level Anchor OU)
    └── Resource-Objects
        ├── Workstations 🔗 [LINKED: WS-Computer-Hardening GPO] 🖥️ (Settings Applied Here)
        └── Servers (Ignores Hardening Baseline)