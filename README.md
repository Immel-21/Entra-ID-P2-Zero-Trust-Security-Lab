# Enterprise Zero-Trust Security & Identity Governance Lab (Microsoft Entra ID P2)

## Project Overview
This project builds upon an existing **Hybrid Identity Infrastructure** (`Lab-test.local` synchronized via Microsoft Entra Connect) to implement advanced **Zero-Trust Security**, **Privileged Access Governance**, and **Automated Identity Lifecycle Management** using **Microsoft Entra ID P2**.

Rather than relying on static permissions or perimeter-only defenses, this architecture enforces continuous verification across users, devices, administrative roles, and real-time threat signals.

---

## Architecture & Security Pillars

[ On-Premises AD DS (DC01) ]                 [ Microsoft Entra ID P2 Tenant ]
+--------------------------+                 +----------------------------------------+

| User Attributes          | ===(Sync)=====> | 1. Dynamic Groups & Auto-Licensing     |
| (Department = Finance)   |                 | 2. Conditional Access (Hybrid Join)    |
+--------------------------+                 | 3. Privileged Identity Mgmt (JIT PIM)  |

                                             | 4. Identity Protection (Risk Policies) |
[ Hybrid Endpoint (Client01) ] <=(Trusted)== +----------------------------------------+
[ Untrusted Host / Tor IP ]  <==(Blocked)==X


---

## Implementation Modules

### Module 1: Automated Lifecycle Management (Dynamic Groups & Group-Based Licensing)
**Objective:** Eliminate manual group administration and license assignment errors by driving cloud access directly from on-premises Active Directory attributes.

* **How It Works:** Created a dynamic security group (`Dyn-Finance-Department`) governed by the membership rule `(user.department -eq "Finance")` and bound **Microsoft Entra ID P2** licenses directly to the group.
* **Hybrid Integration:** Updating a user's `Department` attribute to `Finance` in on-premises Active Directory (`DC01`) and triggering a Delta Sync (`Start-ADSyncSyncCycle -PolicyType Delta`) automatically provisions the user into the cloud security group and assigns their P2 license without administrative intervention.

> **[PLACE SCREENSHOT HERE: Dynamic group membership rule and auto-populated Finance members]**
> *Filename recommendation: `images/01-dynamic-group-licensing.png`*

---

### Module 2: Zero-Trust Device Enforcement (Conditional Access)
**Objective:** Prevent corporate data exfiltration by ensuring cloud applications can only be accessed from trusted, corporate-managed endpoints.

* **Policy Configuration (`CA01-Require-Hybrid-Join-For-Finance`):** Targeted the `Dyn-Finance-Department` security group across **All cloud apps** on Windows platforms, enforcing the **Require Microsoft Entra hybrid joined device** grant control.
* **Security Validation:**
  * **Authorized Endpoint (`Client01`):** Domain-joined and Hybrid Entra Joined workstation authenticated seamlessly via its Primary Refresh Token (PRT).
  * **Unauthorized Endpoint (Personal Host PC):** Unregistered device logins were intercepted and blocked at the identity layer (**Error Code `53003`**).

> **[PLACE SCREENSHOT HERE: Conditional Access policy configuration showing Hybrid Join grant control]**
> *Filename recommendation: `images/02-conditional-access-policy.png`*

> **[PLACE SCREENSHOT HERE: Microsoft sign-in block screen showing Error Code 53003 and Device state: Unregistered]**
> *Filename recommendation: `images/03-ca-untrusted-device-blocked.png`*

---

### Module 3: Just-In-Time (JIT) Privilege Elevation (Privileged Identity Management)
**Objective:** Eliminate standing administrative privileges (24/7 admin access) to minimize the blast radius of credential theft and uphold the **Principle of Least Privilege**.

* **How It Works:** Converted permanent administrative roles (such as *User Administrator*) for technician accounts (`helpdesk`) into **Eligible** assignments inside **Microsoft Entra Privileged Identity Management (PIM)**.
* **Activation Controls:** Configured role activation settings to require Multi-Factor Authentication (MFA), a documented business justification, and a strict **1-hour maximum activation duration**, after which elevated permissions automatically revoke.

> **[PLACE SCREENSHOT HERE: PIM active role assignment countdown or audit log displaying business justification]**
> *Filename recommendation: `images/04-pim-role-activation.png`*

---

### Module 4: Threat Intelligence & Risk-Based Access (Identity Protection)
**Objective:** Automatically detect and block compromised credentials and anonymized connection attempts in real time using Microsoft Threat Intelligence.

* **Policy Configuration (`CA02-Block-High-Signin-Risk`):** Configured a risk-based Conditional Access policy targeting synced corporate groups to automatically **Block access** whenever a login exhibits **Medium or High Sign-in Risk**.
* **Adversarial Simulation:** Simulated an anonymous attacker login using the **Tor Browser** (routing traffic through an IPv6 Tor exit node). Entra ID Protection identified the anonymous proxy vector in real time, enforced the block (**Error Code `53003`**), and logged the telemetry under **Risky sign-ins** and **Sign-in logs**.

> **[PLACE SCREENSHOT HERE: Entra Sign-in logs / Troubleshooting details showing the blocked Tor IPv6 address and Conditional Access failure status]**
> *Filename recommendation: `images/05-identity-protection-tor-block.png`*

---

## Key Security & Governance Takeaways
* **Defense-in-Depth:** Combining device compliance checks (`CA01`) with real-time risk telemetry (`CA02`) ensures that even valid credentials cannot be used from untrusted devices or anonymized networks.
* **Auditability & Zero Standing Access:** PIM provides a complete cryptographic audit trail of *who* elevated their privileges, *when* they did it, and *why*, while ensuring admin accounts remain standard users by default.
* **Administrative Safety:** Scoping Conditional Access policies to dynamic department groups (`Dyn-Finance-Department`) rather than all users prevents accidental lockout of break-glass Global Administrator accounts.
