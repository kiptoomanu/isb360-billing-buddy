# Production-ready release

## What will change
- Audit the key billing, customer portal, hotspot purchase, M-Pesa callback, sign-in, and MikroTik setup paths for production blockers.
- Move Daraja credentials out of ordinary payment settings and protect the Live option; never activate real charges until replacement production credentials and the required passkey are securely entered.
- Fix release-blocking issues found in the app and run the available build checks.
- Publish only after the app-side checks pass, and clearly report any real-device or live-payment checks that still require your equipment or Safaricom account.

## Important limits
- The credentials shared in chat should be replaced with new values through a secure entry flow; they will not be copied from chat into the app.
- A real M-Pesa charge and MikroTik/phone connection cannot be confirmed without your production passkey, router access, and a test phone.