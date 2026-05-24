# Lab Component: Corporate Legal Notice & Interactive Logon Banner

This component of the lab focuses on establishing a mandatory compliance and legal boundary at the operating system layer within the `lakers.local` domain structure. By deploying a centralized **Interactive Logon Banner**, the organization enforces regulatory notice requirements before an identity attempts authentication against a domain asset.

---

## 🎯 Objective & Business Goal

In an enterprise environment, providing clear, unambiguous legal notifications prior to authentication is an essential administrative control. The primary goals of this deployment step are:
* **Establish Legal Compliance:** Inform all operators that system activity is actively monitored, audited, and logged.
* **Define Access Boundaries:** Explicitly state that unauthorized access is strictly prohibited, creating a legal foundation for incident response or corporate liability.
* **Enforce Root-Wide Governance:** Apply this constraint uniformly across the entire enterprise directory layout so that any device joined to the domain inherits the exact same legal baseline.

---

## 🏗️ Architectural Placement & Scope

To ensure maximum coverage without duplicating policy objects, the Group Policy Object (GPO) is linked to the **Top-Level Anchor OU** (`Lakers-Enterprise`). 

Through the standard mechanics of **Active Directory GPO Inheritance**, this policy flows downward to hit all nested containers, ensuring that every computer account located in `Admin-Computers`, `Workstations`, and `Servers` automatically enforces the banner on its next policy cycle.

```text
lakers.local (Domain Root)
└── Lakers-Enterprise (Top-Level Anchor OU) 🔗 [LINKED: Global-Logon-Banner GPO]
    ├── Admin-Objects
    │   └── Admin-Computers ⬇️ (Inherits Policy)
    └── Resource-Objects
        ├── Workstations ⬇️ (Inherits Policy)
        └── Servers      ⬇️ (Inherits Policy)