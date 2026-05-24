# Lab Component: Corporate Password Governance & Cryptographic Hygiene

This component of the lab focuses on aligning the authentication boundary of the `lakers.local` domain with modern corporate security frameworks. By customizing the baseline account policies, the environment eliminates weak credential spaces and establishes a strict operational lifecycle for user authentication tokens.

---

## 🎯 Objective & Business Goal

Weak, static passwords represent one of the primary entry vectors for credential-stuffing and brute-force corporate network breaches. The primary goals of this deployment step are:
* **Eliminate Guessable Credentials:** Enforce multi-tier character complexity requirements to defend against straightforward dictionary and brute-force attacks.
* **Control Password Cycling Lifecycles:** Implement a tight modification window that stops users from circumventing password history rules by immediately rotating through their favorite historical combinations.
* **Enforce Routine Cryptographic Hygiene:** Establish a maximum lifespan for active credentials, reducing the window of utility for compromised tokens.

---

## 🏗️ Architectural Placement & Scope

Unlike general preferences or machine configurations, core account policies (like password restrictions) must be applied uniformly at the domain level to govern all network security principal identities. 

Consequently, these configurations are implemented directly within the **Default Domain Policy**, ensuring the rules flow root-wide and affect every single authenticated account inside the domain.

```text
lakers.local (Domain Root Policy Level) 🔗 [MODIFIED: Default Domain Policy]
└── Lakers-Enterprise (Inherits Active Account Baseline)
    ├── Admin-Objects ➔ Admin-Users 👤 (Governed by Baseline)
    └── Corp-Objects  ➔ Corp-Users  👤 (Governed by Baseline)