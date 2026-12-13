# Roadmap

- [x] Automatic bridge ports during MikroTik linking
- [x] Show plan/usage data in MikroTik setup; sync Online/Offline + plan speed
- [x] Billing portal: pending renewals, confirm payments, issue refunds (linked to customer portal)
- [x] Renewals settle by manual confirmation (user's choice); confirming updates expiry, status and router speed. Card/M-Pesa gateway not wired — awaiting the user's decision to add keys.
- [x] Captive portal /hotspot: buy package via M-Pesa/card, auto-create account, auto-login (live charges need payment keys)
- [x] Router dashboard: active customers, packages, payment confirmed time
- [ ] Daraja keys in Settings → Payments — waiting on user to enter them
- [ ] Sign-up alert emails — waiting on user to connect a domain
- [ ] Run MikroTik setup command and upload login.html — requires access to the user's physical router
- [ ] Verify phone reaches buy page and connects after payment — requires user's router, phone, and active payment credentials
- [ ] Production-readiness audit and release — verify critical app flows, address release blockers, and publish only after safe configuration checks
- [ ] Secure Daraja production credentials — replace credentials shared in chat, collect them securely, and keep Live disabled until the production passkey is supplied and verified
