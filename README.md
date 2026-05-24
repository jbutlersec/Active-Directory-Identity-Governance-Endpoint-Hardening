# Active Directory Identity Governance & Endpoint Hardening Lab

An enterprise-grade, self-hosted deployment focused on identity lifecycle management, structural security boundaries, network resource provisioning, and endpoint hardening within a localized directory infrastructure (`lakers.local`). 

---

## 🎯 What This Lab Is

This project is a dedicated Identity and Access Management (IAM) and Systems Engineering sandbox environment built on Windows Server 2022 and Windows 11 Enterprise. It serves as a hands-on technical environment used to design, deploy, and audit enterprise directory services, access controls, and security baselines. 

Rather than relying on flat, default out-of-the-box configurations, this lab simulates a live corporate infrastructure environment where directory objects, group policies, and permissions are engineered to match industry-standard deployment frameworks.

---

## 🚀 The Core Goals of the Lab

The primary goal of this project is to transition an unmanaged network into a highly secure, hardened, and scalable enterprise ecosystem. The lab is specifically engineered to accomplish the following objectives:

* **Enforce the Principle of Least Privilege (PoLP):** Establish rigid administrative boundaries to isolate privileged accounts and forcefully strip standard corporate users of local administrative rights across domain workstations.
* **Align with Compliance Frameworks:** Implement explicit account security baselines and session management controls (such as inactivity screen locks and legal notice consent banners) mapped directly to **CIS Benchmarks**.
* **Centralize Identity Governance:** Design and build a structured, multi-tier Organizational Unit (OU) topology under a protected anchor container to ensure predictable Group Policy inheritance and scalable asset management.
* **Automate Resource Provisioning:** Achieve zero-touch user workspace onboarding by leveraging Group Policy Preferences (GPP) to dynamically mount network resources based entirely on the authenticated user context.
* **Validate & Audit the Defense Posture:** Verify policy replication, debug network and permission discrepancies, and analyze client-side application behavior using industry-standard diagnostic workflows (`gpresult`).

---

### 👤 Author Information
* **Name:** Jordan Rashard Butler
* **Focus:** Identity and Access Management (IAM) Engineering, Active Directory Domain Services, Infrastructure Security Hardening, & Enterprise Governance.