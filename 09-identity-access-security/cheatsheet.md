# Episode 09: Identity, Access & Security — Cheatsheet

## One-Page Summary

Microsoft Entra ID is Azure's cloud identity service that handles authentication, SSO, and MFA. Entra Domain Services provides managed domain join and LDAP for legacy apps. Authentication methods range from passwords to passwordless (Windows Hello, FIDO2 keys, Authenticator app). Conditional Access policies evaluate signals (user, device, location, risk) to make access decisions. RBAC controls what authenticated users can do by assigning roles at specific scopes. The Zero Trust model assumes breach and verifies every request. Defense in depth uses multiple security layers. Microsoft Defender for Cloud monitors your security posture and provides recommendations.

## Key Facts

- **Entra ID** is not the same as on-premises Active Directory — it is a cloud-native identity service
- **Entra Domain Services** eliminates the need to run domain controllers in the cloud
- **SSO** means one credential set for many applications — fewer passwords to manage and attack
- **MFA** requires at least 2 of: something you know, something you have, something you are
- **Passwordless** is more secure than passwords + MFA because there is no password to steal
- **External Identities** support B2B (partners) and B2C (customers) scenarios
- **Conditional Access** requires signals (who, where, what device) to trigger policies (allow, block, MFA)
- **RBAC** follows the principle of least privilege — grant only the access needed
- RBAC roles are additive — if you have Reader + Contributor, you get both
- **Zero Trust** three principles: verify explicitly, least-privilege access, assume breach
- **Defense in depth** layers: physical, identity, perimeter, network, compute, application, data
- **Defender for Cloud** provides a **Secure Score** rating your security posture (0-100%)

## Authentication Methods Comparison

| Method | Factor(s) | Security | Convenience |
|--------|-----------|----------|-------------|
| Password only | Something you know | Low | High |
| Password + MFA | Know + Have/Are | Medium | Medium |
| Windows Hello | Something you are (biometric) | High | High |
| FIDO2 Security Key | Something you have | High | Medium |
| Authenticator App (passwordless) | Something you have + Are | High | High |

## RBAC Built-in Roles

| Role | Permissions |
|------|------------|
| **Owner** | Full access + can assign roles to others |
| **Contributor** | Full access except cannot assign roles |
| **Reader** | View-only access to all resources |
| **User Access Administrator** | Manage user access (assign roles) but not resources |

## RBAC Scope Hierarchy

```
Management Group
  └── Subscription
        └── Resource Group
              └── Resource
```
Roles assigned at a higher scope are inherited by all child scopes.

## Zero Trust vs Defense in Depth

| Concept | Focus | Approach |
|---------|-------|----------|
| **Zero Trust** | Identity & access decisions | Verify explicitly, least privilege, assume breach |
| **Defense in Depth** | Infrastructure layers | Multiple security layers slow attackers and provide alerts |

## Defense in Depth Layers

| Layer | Examples |
|-------|---------|
| **Physical** | Datacenter security (Microsoft manages) |
| **Identity & Access** | Entra ID, MFA, Conditional Access |
| **Perimeter** | DDoS Protection, Azure Firewall |
| **Network** | NSGs, VNet segmentation, Private Endpoints |
| **Compute** | VM patching, endpoint protection |
| **Application** | Secure coding, vulnerability scanning |
| **Data** | Encryption at rest and in transit, access controls |

## Conditional Access — Signal-Decision-Enforcement

| Signal | Example |
|--------|---------|
| User/Group membership | All marketing department users |
| IP / Location | Block access from outside UK |
| Device | Require compliant/managed device |
| Application | Specific apps need stricter controls |
| Risk detection | Sign-in from unfamiliar location |

| Decision | Action |
|----------|--------|
| Allow | Grant access |
| Block | Deny access |
| Require MFA | Allow only after MFA verification |
| Require compliant device | Allow only from managed devices |
