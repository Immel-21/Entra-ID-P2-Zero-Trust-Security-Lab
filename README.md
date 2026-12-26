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
