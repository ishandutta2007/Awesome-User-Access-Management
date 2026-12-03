# Awesome-User-Access-Management

# Top User Access Management Ecosystem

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

- **[Okta, Microsoft Entra ID, OneLogin](https://www.okta.com/)**  
  Enterprise identity platforms—SSO, MFA, lifecycle workflows, app catalogs, and centralized access policies for workforce and customer use cases.

- **[JumpCloud, Rippling](https://jumpcloud.com/)**  
  Directory-centric and HRIS-tied access management—devices, identity, and application access in a unified operational layer.

- **[BetterCloud, Zluri, Torii, Lumos](https://www.bettercloud.com/)**  
  SaaS access governance—discovery of shadow IT, access reviews, and automated control of who has access to cloud applications.

- **[Dynatrace and other platform-native user management](https://www.dynatrace.com/)**  
  Product- or platform-specific user and role administration often integrated with broader enterprise IAM.

- **[Other commercial access management platforms](https://www.microsoft.com/en-us/security/business/identity-access/microsoft-entra-id)**  
  Additional CIAM, PAM, and SaaS management solutions for access control at scale.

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
