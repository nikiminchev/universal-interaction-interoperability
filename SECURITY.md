# Security and vulnerability research

Prefer service-bound cryptographic authentication (e.g. WebAuthn/FIDO2 where supported) to transferring passwords. Require unique short-lived challenges, authenticated encrypted channels, explicit accessible authorization, least privilege, revocation and accessible recovery. Test phishing, replay, stolen devices, accidental approval, session substitution and compromised endpoints. A compromised target can still compromise an authenticated session.

Legacy password-only systems require explicit risk assessment. Avoid exposing secrets to AI, logs or unnecessary clipboard paths. Never silently correct passwords or security-sensitive commands. Do not bypass authentication or safety-critical controls to improve accessibility.

Remote input arbitration must respect trust boundaries and external layers outside system control. Robot safety controls retain appropriate priority. Test conflicting authorities and failed arbitration.

Invite independent human and AI review, document findings and mitigations, and repeat tests as systems evolve. No security certification or implemented protection is claimed.

Reference foundations: https://www.w3.org/TR/webauthn-2/ and https://www.w3.org/TR/WCAG22/ (background references, not a compliance claim).
