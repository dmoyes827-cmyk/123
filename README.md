# 123

## Upload an iOS build to App Store Connect

The [upload workflow](.github/workflows/app-store.yml) runs on pushes to `main` and can also be started manually from the Actions tab. If the default branch is not `main`, change the workflow's push trigger. This repository does not yet contain the app: add a repository-relative Xcode project with a shared scheme before running the workflow. The app must use `$(CURRENT_PROJECT_VERSION)` for its `CFBundleVersion`, and its marketing version must be configured in the project. The workflow targets a single iOS app; projects with extensions or multiple signing profiles need additional signing and export configuration.

### Apple setup

1. In Certificates, Identifiers & Profiles, register the app's bundle ID and create an Apple Distribution certificate. Export the certificate **with its private key** from Keychain Access as a password-protected `.p12`.
2. Create and download an App Store Connect provisioning profile for that app ID and certificate. Renew and replace both the certificate and profile secrets before they expire.
3. In App Store Connect, create the app record with the same bundle ID. Under **Users and Access → Integrations → App Store Connect API**, create a team API key with access to upload builds (for example, the Developer role). Record the Key ID and Issuer ID and download the `.p8` private key; Apple allows it to be downloaded only once.

### GitHub Actions configuration

A repository administrator must configure these under **Settings → Secrets and variables → Actions**. The workflow cannot create them.

Repository variables:

| Variable | Value |
| --- | --- |
| `XCODE_PROJECT` | Optional repository-relative `.xcodeproj` path; defaults to `PodFind.xcodeproj` |
| `XCODE_SCHEME` | Optional shared scheme; defaults to `PodFind` |
| `APP_BUNDLE_ID` | Optional app bundle ID; defaults to `com.podfind.app` and must match the profile |
| `APPLE_TEAM_ID` | Apple Developer team ID |
| `BUILD_NUMBER_OFFSET` | Optional non-negative integer of at most six digits; defaults to `0` |

Repository secrets:

| Secret | Value |
| --- | --- |
| `APPLE_DISTRIBUTION_CERTIFICATE_BASE64` | Base64-encoded `.p12` including the private key |
| `APPLE_DISTRIBUTION_CERTIFICATE_PASSWORD` | Password used to export the `.p12` |
| `APPLE_PROVISIONING_PROFILE_BASE64` | Base64-encoded App Store Connect `.mobileprovision` |
| `APP_STORE_CONNECT_API_KEY_BASE64` | Base64-encoded downloaded `.p8` key |
| `APP_STORE_CONNECT_KEY_ID` | App Store Connect API Key ID |
| `APP_STORE_CONNECT_ISSUER_ID` | App Store Connect API Issuer ID |

On a Mac, encode each file with `base64 -i /path/to/file | pbcopy` and paste the clipboard contents into its matching secret. Never commit the files, their encoded contents, or passwords. Restrict repository access and rotate credentials if exposed.

The build number is the workflow run number plus `BUILD_NUMBER_OFFSET`. Set the offset high enough that the first generated number exceeds any existing build number for the same marketing version in App Store Connect; do not lower it later. A GitHub rerun reuses the same run number, so start a new workflow run instead if that build number was already uploaded.

Check the run's build logs for signing or upload errors. A successful upload still requires Apple's processing and, for external testers, beta review.