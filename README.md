# Okta SAML SSO for SendGrid

> **Loom walkthrough (3 min):** _link coming soon_

**Real work project (Nov 2026).** Added SendGrid to Okta from the Okta Integration Network (OIN) so people sign in to SendGrid with their Okta account over **SAML 2.0**, instead of a separate SendGrid password.

**Tools:** Okta (OIN app, SAML 2.0, authentication policy), SendGrid SSO settings
**Status:** ✅ Live for users

## What I configured

| Setting | Value |
| --- | --- |
| Integration | SendGrid from the Okta Integration Network |
| Sign on method | SAML 2.0 |
| Supported flows | IdP initiated (Okta dashboard) and SP initiated (SendGrid login page) |
| Provisioning | Just in time (JIT): SendGrid creates the account on first sign in |
| Application username | Okta username |
| Authentication policy | Any two factors |
| Signing certificate | SHA-2, valid to 2036 |

## How SAML trust works here

```
Okta (Identity Provider)                     SendGrid (Service Provider)
Issuer + Embedded Link + signing cert ─────▶ SendGrid SSO settings ("Okta")
                                              │
SendGrid integration ID ◀──────────────────── Single Sign On URL / Audience (SP Entity ID)
```

Each side gets the other's details: SendGrid trusts Okta's issuer and certificate, and Okta needs SendGrid's integration ID so its SAML assertion goes to the right place.

## Steps

1. **Added SendGrid** from the OIN catalog and chose SAML 2.0.
   ![Add SendGrid](screenshots/01-okta-add-sendgrid-saml.png)
2. **Followed the vendor setup instructions** in Okta: in SendGrid, created an SSO configuration named Okta with the SAML Issuer ID, Embedded Link and certificate, and turned on JIT provisioning.
   ![Setup instructions](screenshots/02-sendgrid-setup-instructions.png)
3. **Copied SendGrid's SP Entity ID** back into Okta as the SendGrid integration ID.
4. **Confirmed the Sign On settings,** the SHA-2 signing certificate and the "any two factors" authentication policy.
   ![Sign On settings](screenshots/03-okta-sendgrid-sign-on-settings.png)

## Key takeaways

- **OIN apps save time.** The catalog app already knows SendGrid's SAML format; the work is exchanging IDs and the certificate correctly.
- **Pick SHA-2.** The app showed an older SHA-1 certificate as inactive and SHA-2 as active.
- **JIT provisioning creates accounts, but does not remove them.** Leavers still need deprovisioning in SendGrid, which is worth a follow up (SCIM, if supported, or an offboarding step).

*Screenshots are redacted: app IDs, URLs and certificate data are covered.*
