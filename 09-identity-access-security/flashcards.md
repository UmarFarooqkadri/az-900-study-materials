# Episode 9: Identity, Access, and Security - Flashcards

### Q: What is Microsoft Entra ID (formerly Azure Active Directory)?
**A:** Microsoft Entra ID is a cloud-based identity and access management service. It provides authentication, single sign-on, application management, and device management. It is used by IT admins, app developers, and end users to control access to resources.

### Q: What is Single Sign-On (SSO)?
**A:** SSO allows a user to sign in once and use that credential to access multiple applications and resources from different providers. Users only need to remember one set of credentials, and access is tied to a single identity, simplifying security management.

### Q: What is Multi-Factor Authentication (MFA)?
**A:** MFA requires two or more verification elements to prove identity: something you know (password), something you have (phone or hardware token), and/or something you are (biometric like fingerprint). MFA dramatically reduces the risk of compromised credentials.

### Q: What are passwordless authentication methods in Azure?
**A:** Azure supports three passwordless methods: Windows Hello for Business (biometric or PIN tied to device), Microsoft Authenticator app (phone-based approval), and FIDO2 security keys (physical hardware keys). These eliminate password vulnerability while maintaining strong security.

### Q: What is Conditional Access in Entra ID?
**A:** Conditional Access policies are if-then statements that evaluate signals (user identity, location, device, application, risk level) to make access decisions. For example, if a user signs in from an unusual location, then require MFA. Conditional Access requires Entra ID Premium.

### Q: What is Role-Based Access Control (RBAC)?
**A:** RBAC lets you assign permissions to users, groups, and applications at a specific scope (management group, subscription, resource group, or resource). It follows the principle of least privilege, granting only the access needed. Built-in roles include Owner, Contributor, and Reader.

### Q: What is the Zero Trust security model?
**A:** Zero Trust assumes everything is on an open and untrusted network, even resources behind the corporate firewall. It operates on three principles: verify explicitly (always authenticate and authorise), use least-privilege access, and assume breach (minimise blast radius and segment access).

### Q: What is the defense-in-depth security model?
**A:** Defense-in-depth uses a layered approach to security, with seven layers: physical security, identity and access, perimeter, network, compute, application, and data. If one layer is breached, the remaining layers continue to protect the assets.

### Q: What is Microsoft Defender for Cloud?
**A:** Defender for Cloud is a security monitoring service that provides threat protection across Azure, on-premises, and multi-cloud environments. It assesses your resources against security benchmarks, provides a secure score, and offers recommendations to improve your security posture.

### Q: What is a secure score in Defender for Cloud?
**A:** The secure score is a percentage-based measurement of your organisation's security posture. It increases as you remediate security recommendations. A higher score means more identified recommendations have been implemented, reducing your attack surface.

### Q: What is the difference between authentication and authorisation?
**A:** Authentication (AuthN) verifies the identity of a person or service -- proving who they are. Authorisation (AuthZ) determines what level of access an authenticated person or service has -- deciding what they can do. Authentication always happens before authorisation.

### Q: How does RBAC apply at different scopes?
**A:** RBAC permissions are inherited downward. A role assigned at the management group level is inherited by all subscriptions, resource groups, and resources beneath it. This allows efficient access management at scale while maintaining granular control where needed.
