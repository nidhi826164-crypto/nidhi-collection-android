# Nidhi Collection Android starter (Hindi + English foundation)

## Important status
This is a **starter source project**, not a finished business app and not an APK.
It currently builds a basic Android screen. Sales/Purchase/Stock forms, reports,
role enforcement, phone OTP flow, and Firestore data operations still need to be
implemented and tested before real business use.

## Firebase setup
1. Firebase Console -> Project settings -> Your apps -> Add app -> Android.
2. Android package name must be exactly: `com.nidhicollection.app`
3. Download `google-services.json` and place it in the `app/` folder.
4. Authentication -> Sign-in providers -> Phone must be enabled.
5. Firestore should remain in locked/production mode until correct security rules
   are deployed. Do not publish permissive rules.

## Build using GitHub Actions from a phone
1. Create a private GitHub repository.
2. Upload the contents of this ZIP (not the ZIP itself) to the repository root.
3. Add `google-services.json` inside `app/` using GitHub's file upload interface.
   Treat it as configuration; never upload service-account private keys.
4. Open Actions -> Build Android APK -> Run workflow.
5. When successful, open the workflow run -> Artifacts -> download
   `Nidhi-Collection-debug-apk`.
6. Install the APK on your Android phone. Android may ask permission to install
   apps from that browser/file manager.

## Firebase OTP note
Phone OTP on Android requires the app's SHA-1 and SHA-256 fingerprints to be
registered in Firebase Project settings. The GitHub workflow can be extended
to print Gradle signing fingerprints; configure these in Firebase before
testing OTP. SMS delivery and Firebase quotas/region policy apply.

## Security
The initial Firestore rules `allow read, write: if false` deny all client access.
Keep them that way until the app's authentication UID mapping and tested
Owner/Employee rules are implemented. A Firestore document field such as
`role: Owner` alone does not securely grant Owner access.
