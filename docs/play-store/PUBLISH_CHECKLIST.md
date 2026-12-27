# SuperBill - Play Store Publish Checklist

Application ID: com.moharoon11.storemanagementapp
App label: SuperBill
Backend: https://easybilling.runasp.net/api

## Code / build
- [x] Set namespace and applicationId to com.moharoon11.storemanagementapp
- [x] Move MainActivity to com.moharoon11.storemanagementapp package
- [x] Release signing reads android/key.properties when present, otherwise debug signing
- [x] Add android/key.properties.example (do not commit real key.properties)
- [x] Gitignore android/key.properties, *.jks, *.keystore
- [ ] Create upload keystore and android/key.properties locally (never commit)
- [ ] Bump version in pubspec.yaml (versionName/versionCode)
- [ ] Build release app bundle: flutter build appbundle --release
- [ ] Test release build on a real device (login, billing, API https://easybilling.runasp.net/api)

## Play Console
- [ ] Create app in Google Play Console with application ID com.moharoon11.storemanagementapp
- [ ] Enroll in Play App Signing
- [ ] Complete store listing (see LISTING.md): name, short/full description, category
- [ ] Upload app icon, feature graphic, and phone screenshots
- [ ] Host privacy policy (see PRIVACY_POLICY.md) at a public URL and add it; replace [ADD CONTACT EMAIL]
- [ ] Add contact email
- [ ] Complete Data safety form
- [ ] Complete content rating questionnaire
- [ ] Set target audience and ads declaration
- [ ] Upload .aab to internal testing, test, then promote to production

## Before release
- [ ] Confirm backend is production-ready and reachable over HTTPS
- [ ] Remove test accounts/data
- [ ] Final review of listing and privacy policy drafts
