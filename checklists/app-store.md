# iOS App Store submission

What has cost me review rounds, so it does not cost you.

## Before you build the release

- [ ] Bump `version` in `app.json` (bug fix: last number, feature: middle, redesign: first).
- [ ] Backend changes are deployed first. The new app must not depend on an API that is not live yet.
- [ ] Build with a development or production build, not Expo Go. Expo Go cannot run custom native modules.
- [ ] Install Expo packages with `npx expo install <pkg>` so versions match your SDK. Version mismatches are the most common build failure.

## Build and test

- [ ] `npx eas-cli build --platform ios --profile production`
- [ ] `npx eas-cli submit --platform ios --latest` to send it to TestFlight.
- [ ] Install from TestFlight on a real device and run every critical flow: sign up, sign in, the core action, payments, settings, sign out.

## Things reviewers reject

- [ ] **Login they cannot get past.** If you use phone OTP, create a reviewer test account with a fixed code and put it in the review notes.
- [ ] **Account deletion.** If users can create an account, they must be able to delete it from inside the app.
- [ ] **Privacy labels** in App Store Connect match what your analytics and SDKs actually collect.
- [ ] **Permission prompts** (camera, location, photos) each have a clear purpose string.
- [ ] **Digital goods** sold inside the app go through in-app purchase.
- [ ] **No placeholder content,** broken links or "coming soon" screens.

## Listing

- [ ] Name (30 chars) and subtitle (30 chars) carry your main keyword.
- [ ] Keywords field (100 chars), no repeats of words in the name.
- [ ] Screenshots lead with the outcome, not the login screen.
- [ ] Support URL and privacy policy URL work.
