# DugeunLive Privacy Policy

**Effective:** 2026-05-17
**Version:** 1.0

CrossFit Able Geoyeo ("Company") operates the DugeunLive mobile app ("Service"). This policy
summarizes how we collect, use, and protect personal information, in compliance with the
Korean Personal Information Protection Act (PIPA) and Apple App Store Review Guidelines.

> ⚠️ Legal review recommended. This is a translation summary of the Korean original;
> the Korean version (privacy-policy-ko.md) is the authoritative document for Korean users.

## 1. Information We Collect

- **Account data**: email, name, phone number, gym affiliation
- **Health data** (sensitive — separate consent required):
  - Real-time heart rate (BPM) during workouts
  - Resting heart rate, estimated maximum heart rate (from Apple HealthKit)
  - Time spent in each heart rate zone (1–5)
- **Optional**: profile photo (avatar)
- **Automatically collected**: device identifier (Apple `identifierForVendor`), app usage
  timestamps, session statistics

We do not collect advertising identifiers (IDFA), location data, microphone, or camera input.

## 2. How We Use Your Data

- Real-time heart rate monitoring on coach dashboard
- Personalized heart rate zone calculation (Karvonen formula)
- Session recording and personal review
- Coach approval and gym membership management
- Safety alerts when sustained max-zone intensity is detected

## 3. Data Sharing

We do not sell or share your data with third parties for advertising. Your health and
activity data is visible only to coaches of the same gym you join. Service operation
requires:

| Processor | Purpose | Location |
|---|---|---|
| Google LLC | Firebase Authentication, Cloud Firestore | Seoul (asia-northeast3) |
| Apple Inc. | Sign in with Apple, HealthKit (on-device), APNs push | User device + USA |

## 4. Your Rights

- View your data: in-app **Settings**
- Edit your data: in-app **Settings** or contact your coach
- Delete your account: in-app **Settings → Delete Account** (immediate deletion)
- Withdraw consent: contact cfablegy.info@gmail.com
- Right to portability: email request to cfablegy.info@gmail.com

## 5. Data Retention

- Account data: until account deletion
- Health data: until account deletion
- Anonymous gym statistics: 1 year for operational analytics
- Backups (Google Firebase): per Firebase's standard retention (auto-managed)

## 6. Security

- TLS 1.2+ for all network traffic
- Firebase ID tokens managed by the Firebase Auth SDK (stored in iOS Keychain)
- Firestore Security Rules (per-document, per-user) enforce access scope
- iOS file protection (`.completeFileProtection`) for on-device data
- Excluded from iCloud/iTunes backups

## 7. Children's Privacy

This service is not intended for users under 18. If a minor accesses the service, parental
consent is required at sign-up.

## 8. Contact

- Data Protection Officer: cfablegy.info@gmail.com
- Response time: 3 business days

## 9. Changes to This Policy

We will notify users 7 days in advance for non-material changes, 30 days in advance with
explicit re-consent for material changes (purpose, categories, third-party sharing).
