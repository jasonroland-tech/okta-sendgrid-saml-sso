# SendGrid Single Sign On with Okta SAML

> **Loom walkthrough (3 min):** _link coming soon_

**Lab 14: a real production project from my current role (Nov 2026).**

**The problem:** SendGrid accounts each had their own password, outside Okta's MFA and outside the offboarding process. That's another password to phish and another account to forget when someone leaves.

**What I built:** SendGrid from the Okta Integration Network (OIN) over **SAML 2.0**, with both IdP initiated (Okta dashboard) and SP initiated (SendGrid login page) sign in, just in time account creation, and an authentication policy requiring two factors.

**Outcome:** people sign in to SendGrid with their Okta account and MFA, with no separate SendGrid password. It's live for users.

| | |
| --- | --- |
| **Tools** | Okta Integration Network app, SAML 2.0, Okta authentication policies, SendGrid SSO settings |
| **Skills** | SAML federation, IdP and SP configuration, certificate management, just in time provisioning, vendor integration |
| **Status** | ✅ Live for users |

---

## Architecture

```mermaid
flowchart LR
    U["User"] -- "Okta dashboard tile<br/>or SendGrid login page" --> OK
    subgraph OK["Okta (Identity Provider)"]
        POL["Authentication policy<br/>any two factors"]
        APP["SendGrid OIN app<br/>SHA-2 signing certificate"]
    end
    OK -- "signed SAML assertion" --> SG["SendGrid (Service Provider)<br/>SSO configuration 'Okta'<br/>JIT creates the account on first sign in"]
```

**Trust is exchanged in both directions:** SendGrid trusts Okta's issuer, sign in link and certificate, and Okta needs SendGrid's integration ID so the assertion goes to the right place.

| Setting | Value |
| --- | --- |
| Integration | SendGrid from the Okta Integration Network |
| Sign on method | SAML 2.0 |
| Supported flows | IdP initiated and SP initiated |
| Provisioning | Just in time: SendGrid creates the account on first sign in |
| Application username | Okta username |
| Authentication policy | Any two factors |
| Signing certificate | SHA-2, valid to 2036 |

---

## Prerequisites

| Need | Details |
| --- | --- |
| Okta | Application Administrator or Super Admin |
| SendGrid | Admin access to create an SSO configuration |
| Authentication policy | One that requires two factors, applied to the app |

---

## How it works

### 1. Add SendGrid from the Okta Integration Network
The catalog app already knows SendGrid's SAML format; the work is exchanging IDs and the certificate correctly.

<img src="screenshots/01-okta-add-sendgrid-saml.png" width="850" alt="Adding SendGrid from the OIN with SAML 2.0">

### 2. Configure SendGrid with Okta's details
Following the vendor instructions inside Okta, I created an SSO configuration in SendGrid named Okta with the SAML issuer, embedded sign in link and certificate, and turned on just in time provisioning. Then I copied SendGrid's SP Entity ID back into Okta as the integration ID.

<img src="screenshots/02-sendgrid-setup-instructions.png" width="850" alt="SendGrid setup instructions in Okta">

### 3. Confirm the sign on settings
Verified the SHA-2 signing certificate is active and the authentication policy requires two factors.

<img src="screenshots/03-okta-sendgrid-sign-on-settings.png" width="850" alt="SendGrid Sign On settings in Okta">

---

## Results

| Test | Expected | Result |
| --- | --- | --- |
| IdP initiated | Okta dashboard tile signs in to SendGrid | ✅ |
| SP initiated | SendGrid login page redirects to Okta and back | ✅ |
| MFA | Authentication policy requires two factors | ✅ |
| Just in time | Account created on first sign in | ✅ |
| Certificate | SHA-2 active | ✅ |

---

## Verification checklist

- [x] SendGrid added from the OIN with SAML 2.0
- [x] SendGrid SSO configuration has Okta's issuer, sign in link and certificate
- [x] SendGrid's integration ID saved in Okta
- [x] SHA-2 signing certificate active
- [x] Authentication policy requires two factors
- [x] IdP initiated and SP initiated sign in both work
- [x] Account created on first sign in

---

## Lessons learned

- **OIN apps save time,** but both sides still need each other's details. Most SAML problems are a mismatched ID or URL.
- **Pick SHA-2.** The app showed an older SHA-1 certificate as inactive and SHA-2 as active.
- **Just in time creates accounts but doesn't remove them.** Leavers still need deprovisioning in SendGrid.

## What I'd do next

- **Close the offboarding gap** with SCIM if SendGrid supports it on our plan, or add SendGrid to the offboarding checklist.
- **Turn off password sign in** for SSO users in SendGrid so the old credentials can't be used.
- **Track the certificate expiry** with other renewals.

More detail: [build log](docs/build-log.md).

*Screenshots are redacted: app IDs, URLs and certificate data are covered.*

---

## My identity portfolio

| # | Lab | Focus |
| --- | --- | --- |
| 1 | [active-directory-lab](https://github.com/jasonroland-tech/active-directory-lab) | Active Directory domain in Azure |
| 2 | [hybrid-identity-lab](https://github.com/jasonroland-tech/hybrid-identity-lab) | AD to Entra ID with Cloud Sync |
| 3 | [identity-lifecycle-jml-lab](https://github.com/jasonroland-tech/identity-lifecycle-jml-lab) | Joiner, mover, leaver automation |
| 4 | [entra-conditional-access-lab](https://github.com/jasonroland-tech/entra-conditional-access-lab) | Conditional Access and break glass |
| 5 | [entra-saml-sso-lab](https://github.com/jasonroland-tech/entra-saml-sso-lab) | SAML single sign on |
| 6 | [okta-terraform-iac](https://github.com/jasonroland-tech/okta-terraform-iac) | Okta managed as code with Terraform |
| 7 | [okta-aws-identity-center](https://github.com/jasonroland-tech/okta-aws-identity-center) | Okta SSO and SCIM into AWS |
| 8 | [azure-rbac-policy-lab](https://github.com/jasonroland-tech/azure-rbac-policy-lab) | Azure RBAC, custom roles and Policy |
| 9 | [entra-pim-access-reviews-lab](https://github.com/jasonroland-tech/entra-pim-access-reviews-lab) | Just in time access and access reviews |
| 10 | [okta-identity-audit](https://github.com/jasonroland-tech/okta-identity-audit) | Okta identity audit with Python |
| 11 | [entra-workload-identities-lab](https://github.com/jasonroland-tech/entra-workload-identities-lab) | App registrations, managed identity and consent |
| 12 | [salesforce-access-automation](https://github.com/jasonroland-tech/salesforce-access-automation) | Salesforce provisioning with Okta Workflows (real work) |
| 13 | [okta-wordpress-oidc-migration](https://github.com/jasonroland-tech/okta-wordpress-oidc-migration) | WordPress SSO moved from SAML to OIDC (real work) |
| 14 | **okta-sendgrid-saml-sso** (this repo) | SendGrid SSO with Okta SAML (real work) |
