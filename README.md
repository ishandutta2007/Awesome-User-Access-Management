# Awesome-User-Access-Management

## Top User Access Management Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on IAM, SSO, User Provisioning, Access Control, Directory Services & SaaS Access Governance*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **User Access Management**. These systems control who can sign in, what they can reach, and how access is granted or revoked across applications and infrastructure.



**Examples** include Dynatrace User Management, Okta, Microsoft Entra ID, JumpCloud, Rippling, BetterCloud, Zluri, Torii, Lumos, and OneLogin.



**Open-source emphasis**: Modern identity and access management is strong in open source. **Keycloak**, **Authentik**, **FreeIPA**, **ZITADEL**, **Casdoor**, **Ory**, **midPoint**, and related authorization engines cover SSO, directories, and access control. This section is heavily expanded.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saas-hosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

### Sector Overview & Market Dynamics

The global Identity and Access Management (IAM) market is estimated at **$24.3B–$29.7B in 2026** (up from ~$21.1B–$26.8B in 2025), growing at an 11%–17% CAGR driven by zero-trust adoption and cloud migration. The sector is **moderately fragmented**: while hyperscalers and major platforms (such as Microsoft and Okta) anchor the core workforce identity layer, hundreds of specialized vendors compete across niche sub-segments like SaaS access governance, PAM, IGA, and machine/AI-agent identity.

| Product | Description | Starting Tier Pricing | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Microsoft Entra ID](https://www.microsoft.com/en-us/security/business/identity-access/microsoft-entra-id)** | Enterprise identity platform—SSO, conditional access, identity governance, and risk-based protection integrated with Microsoft 365 & Azure. | **$7/user/month** (Plan 1, standalone); Plan 2 at $10/user/month | **Free Forever Tier:** $0 for basic directory sync, SSO, and tenant-wide MFA (no conditional access); External ID free up to **50,000 MAUs**. | **$60B+/quarter** Microsoft Cloud revenue (Microsoft) |
| **[Okta](https://www.okta.com/)** | Workforce Identity Cloud—SSO, Adaptive MFA, Universal Directory, and lifecycle workflows. | **$6/user/month** (Starter Tier, billed annually) | **30-day free trial:** Capped at **10 active users**, **1 active admin**, and **5 automated workflows**. | **~$35B** market cap; **$2.92B** FY26 revenue |
| **[Dynatrace](https://www.dynatrace.com/)** | Platform-native user, role, and full-stack observability/security administration via Dynatrace Platform Subscription (DPS). | **$7/host/month** (Foundation & Discovery); Full-Stack from $58 per 8 GiB host/month | **15-day free trial:** Full platform capabilities and sandbox access; no permanent free tier. | **~$12.5B–$14B** market cap; **$2.02B** FY26 revenue |
| **[Rippling](https://www.rippling.com/)** | Unified HRIS, IT, and access management—employee lifecycle, device management, and app provisioning. | **$8/employee/month** (core workforce platform, plus ~$35–$40/month base fee) | **No permanent free tier:** Demo-gated; targeted limited-time trials/promos for select IT/device modules upon sales qualification. | **~$11B–$13B+** private valuation |
| **[JumpCloud](https://jumpcloud.com/)** | Cloud directory platform—device management, SSO, MFA, and unified IT/identity operations. | **$9/user/month** (Device Management, billed annually); SSO from $11/user/month | **30-day free trial:** Full platform capabilities for new sign-ups (legacy 10-user/10-device free tier grandfathered pre-Feb 2024). | **~$2.56B–$2.63B** private valuation; **~$150M–$200M** est. ARR |
| **[OneLogin](https://www.onelogin.com/)** | Workforce SSO, SmartFactor MFA, and directory integrations (owned by One Identity). | **$3/user/month** (Basic/Essentials tier) | **30-day free trial:** Core SSO/MFA and app catalog testing; advanced adaptive policies require paid tier or custom sandbox. | **~$400M–$600M** est. acquisition value (~$70M pre-acquisition revenue) |
| **[BetterCloud](https://www.bettercloud.com/)** | SaaS access governance—shadow IT discovery, automated onboarding/offboarding, and SaaS DLP (acquired by CoreStack). | **$1/user/month** (basic monitoring listed); Pro/Enterprise via custom quote | **Free Spend Optimization Basic ($0/mo)** for app visibility; **30-day Enterprise trial** / **21-day File Governance trial** (user/workflow capped). | **~$210M+** peak private valuation; **~$67M** est. ARR |
| **[Torii](https://www.toriihq.com/)** | SaaS & AI management platform—shadow IT discovery, license optimization, and access workflows (acquired by Freshworks). | **~$2.50–$2.75/user/month** (baseline directory index; custom annual quotes) | **14–30 day PoC trial** upon request: Scoped to a limited number of connected apps and employee data connectors. | **~$200M** Series B valuation; **~$17M–$22M** est. ARR |
| **[Lumos](https://www.lumos.com/)** | Identity governance for humans, non-human identities (NHIs), and AI agents—AppHQ and automated access reviews. | **Custom quote** (per-employee/month subscription; ~10–15% multi-year discounts) | **No self-serve free trial:** Offers a **free identity assessment** and customized platform demo mapped to your stack. | **~$100M–$250M** est. private valuation; **~$10M–$50M** est. revenue |
| **[Zluri](https://www.zluri.com/)** | SaaS management and IGA—app discovery, access reviews, and automated provisioning (acquired by Info-Tech). | **Custom quote** (typical minimum commitment **~$50,000/year** for 50–1,000+ employees) | **No public free tier or self-serve trial:** Selective sales-qualified **PoC sandbox** evaluations only. | **~$10M–$15M** est. ARR ($32M total funding) |



## Open-Source GitHub Projects



### Identity Providers & SSO Platforms



- **[Keycloak](https://github.com/keycloak/keycloak)**  

  Leading open-source IAM—SSO (OIDC/SAML), user federation, MFA, admin APIs, fine-grained authorization, and growing lifecycle workflows (Apache-2.0).



- **[Authentik](https://github.com/goauthentik/authentik)**  

  Open identity provider—SSO, MFA, flows, and flexible policies with a modern UI and strong self-host story.



- **[ZITADEL](https://github.com/zitadel/zitadel)**  

  Open identity and access management—multi-tenancy, project-based access, automation APIs, and event-driven design.



- **[Casdoor](https://github.com/casdoor/casdoor)**  

  Open UI-first identity platform—SSO, user management, organizations, and application access control.



- **[Ory (Kratos, Hydra, Keto, Polis)](https://github.com/ory)**  

  Open identity stack—account management, OAuth2/OIDC, permissions, and session management for custom access architectures.



- **[Authelia](https://github.com/authelia/authelia)**  

  Open authentication and authorization portal—SSO and 2FA for self-hosted services behind reverse proxies.



- **[Kanidm](https://github.com/kanidm/kanidm)**  

  Open identity management system written in Rust—modern design focused on security and simplicity.



### Directory & Centralized User Stores



- **[FreeIPA](https://github.com/freeipa/freeipa)**  

  Open Linux identity management—centralized users, groups, sudo policies, and host-based access control for on-prem and hybrid fleets.



- **[OpenLDAP](https://github.com/openldap/openldap)**  

  Classic open directory server—foundation for many custom and commercial access management deployments.



### Identity Governance & Provisioning



- **[midPoint (Evolveum)](https://github.com/Evolveum/midpoint)**  

  Open Identity Governance and Administration (IGA)—provisioning, roles, access certification, SoD, and full lifecycle control (Apache-2.0 / EUPL).



- **[Apache Syncope](https://github.com/apache/syncope)**  

  Open identity management and provisioning—synchronization, workflows, policies, and SCIM support (Apache-2.0).



### Fine-Grained Authorization



- **[OpenFGA](https://github.com/openfga/openfga)**  

  Open relationship-based access control inspired by Google Zanzibar—scalable authorization for complex permission models.



- **[Cerbos](https://github.com/cerbos/cerbos)**  

  Open policy-based authorization—externalize access decisions from application code with a simple policy language.



- **[Oso](https://github.com/osohq/oso)**  

  Open authorization framework—policy-as-code patterns for application-level access control.



- **[Casbin](https://github.com/casbin/casbin)**  

  Open access control library—supports ACL, RBAC, ABAC, and multiple language bindings.



### Additional Strong Open-Source Options



- **Full SSO + user admin**: Keycloak or Authentik.

- **Multi-tenant product access**: ZITADEL or Casdoor.

- **Composable cloud-native identity**: Ory stack.

- **Linux/domain style directory**: FreeIPA + OpenLDAP.

- **Enterprise IGA layer**: midPoint on top of any IdP.

- **App-level fine-grained auth**: OpenFGA, Cerbos, or Casbin.

- Commercial platforms still lead for massive SaaS app catalogs, HRIS connectors, and turnkey discovery of shadow access.



**Frameworks for building custom systems**:  

**Keycloak** or **Authentik** as the IdP; **midPoint** for governance and provisioning; **OpenFGA**/**Cerbos** for application authorization; **FreeIPA**/LDAP for traditional directory needs; SCIM connectors to push access into SaaS.  

Fully open user access management is production-ready for organizations that need control, auditability, and independence from vendor lock-in.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS/hosted or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- Access management systems are high-impact security controls—misconfiguration can lock users out or leave excessive permissions. Enforce least privilege, MFA, logging, and regular access reviews. Self-hosted identity stores require hardened deployment and backup practices.

- Open-source tools offer full control and transparency. SaaS platforms shift operational burden, connector maintenance, and scale to the vendor. Neither replaces clear ownership of who can grant access and documented joiner/mover/leaver processes.



---



**Made for identity engineers, IT admins, and security teams who need reliable, auditable user access control.**  

Let's expand open user access management while recognizing the connector breadth and operational polish of leading commercial IAM and SaaS governance platforms.
