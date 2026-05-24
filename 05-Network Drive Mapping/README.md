# Lab Component: Automated Resource Provisioning & Network Drive Mapping

This component of the lab focuses on engineering a zero-touch workspace environment within the `lakers.local` domain. By deploying **Group Policy Preferences (GPP)**, the infrastructure automates the dynamic mapping of enterprise storage assets directly to the client endpoint based on the authenticated user context.

---

## 🎯 Objective & Business Goal

Manually assigning network resource paths to individual workstations is an inefficient, unscalable practice that degrades onboarding speed and introduces persistent administrative overhead. The primary goals of this infrastructure step are:
* **Automate Workspace Onboarding:** Dynamically deliver centralized network file shares to users upon authentication without manual IT intervention.
* **Streamline the User Experience:** Present storage assets cleanly within File Explorer using consistent, intuitive drive letter mappings (e.g., `S:` for Corporate Share).
* **Maintain Contextual Security:** Ensure network file paths execute cleanly under the logged-in user's explicit security identifier (SID), matching corporate security standards.

---

## 🏗️ Architectural Placement & Scope

To target human identities rather than physical machine hardware, the `User-Drive-Mappings` GPO is linked directly to the **Corp-Users Organizational Unit**. 

Because drive mappings are a user-scoped preference, linking the policy here ensures that the configuration runs seamlessly during the user logon sequence, regardless of which domain-joined workstation the user authenticates from.

```text
lakers.local (Domain Root)
└── Lakers-Enterprise (Top-Level Anchor OU)
    └── Corp-Objects
        └── Corp-Users 🔗 [LINKED: User-Drive-Mappings GPO] 👤 (Applies to Users at Logon)