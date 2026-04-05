# Episode 09: Identity, Access & Security — Reference

## Key Terms and Definitions

| Term | Definition |
|------|-----------|
| **Microsoft Entra ID** | Azure's cloud-based identity and access management service (formerly Azure Active Directory). Handles authentication, SSO, application management, and device registration |
| **Entra Domain Services** | A managed domain service that provides domain join, group policy, LDAP, and Kerberos/NTLM authentication without needing to deploy domain controllers in the cloud |
| **Authentication (AuthN)** | The process of verifying a user's identity — proving you are who you claim to be |
| **Authorisation (AuthZ)** | The process of determining what an authenticated user is allowed to do — what resources and actions they can access |
| **Single Sign-On (SSO)** | A user signs in once and gains access to multiple applications without re-entering credentials. Reduces password fatigue and improves security |
| **Multi-Factor Authentication (MFA)** | Requires two or more verification methods: something you know (password), something you have (phone/token), something you are (biometric) |
| **Passwordless Authentication** | Authentication without a password, using methods like Windows Hello (biometric), FIDO2 security keys, or the Microsoft Authenticator app |
| **External Identities** | Allows people outside your organisation (partners, vendors, customers) to use their own credentials (Google, Facebook, or their own Entra ID) to access your apps |
| **Conditional Access** | Policies that evaluate signals (user, device, location, risk level) and make access decisions (allow, block, require MFA). Requires Entra ID P1 or P2 licensing |
| **Role-Based Access Control (RBAC)** | Grants permissions based on roles assigned to users, groups, or service principals at a specific scope (management group, subscription, resource group, or resource) |
| **Zero Trust** | A security model that assumes breach and verifies every request explicitly. Principles: verify explicitly, use least-privilege access, assume breach |
| **Defense in Depth** | A layered security approach where multiple layers of protection (physical, network, identity, application, data) slow down an attack and provide telemetry |
| **Microsoft Defender for Cloud** | A cloud security posture management (CSPM) and workload protection platform. Provides security recommendations, secure score, and threat protection across Azure, on-premises, and multi-cloud |

## Official Microsoft Documentation

- [Describe Azure identity, access, and security](https://learn.microsoft.com/en-gb/training/modules/describe-azure-identity-access-security/) — MS Learn module for Episode 09
- [Microsoft Entra ID overview](https://learn.microsoft.com/en-us/entra/fundamentals/whatis) — Identity service documentation
- [Entra Domain Services overview](https://learn.microsoft.com/en-us/entra/identity/domain-services/overview) — Managed domain services
- [Conditional Access overview](https://learn.microsoft.com/en-us/entra/identity/conditional-access/overview) — Policy-based access control
- [Azure RBAC overview](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview) — Role-based access control
- [Zero Trust model](https://learn.microsoft.com/en-us/security/zero-trust/) — Microsoft Zero Trust guidance
- [Microsoft Defender for Cloud](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-cloud-introduction) — Cloud security posture

## Related Azure Services

| Service | Relevance |
|---------|-----------|
| **Microsoft Entra ID** | Central identity provider for all Azure and Microsoft 365 services |
| **Entra Domain Services** | Managed AD DS for legacy apps that need domain join/LDAP/Kerberos |
| **Azure Key Vault** | Stores and manages secrets, certificates, and encryption keys |
| **Azure DDoS Protection** | Network-level protection as part of defense-in-depth |
| **Azure Firewall** | Network-level filtering as part of defense-in-depth |
| **Microsoft Sentinel** | Cloud-native SIEM for security event analysis |
| **Microsoft Defender for Cloud** | CSPM and workload protection across hybrid environments |

## Exam Domain

**Azure Architecture and Services (35-40%)** — Describe Azure identity, access, and security
