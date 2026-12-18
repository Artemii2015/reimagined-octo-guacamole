# NEXUS AI 3.0 iOS build

This isolated project contains the mobile source and a manually triggered GitHub Actions workflow.

Review all staged source files and the lockfile before uploading to your own private repository. Never upload NEXUS-ACCESS.txt, credentials, or private-deploy.

On GitHub open Actions -> Build Nexus AI IPA -> Run workflow. Check the included Actions minutes first; do not enable paid usage without permission. When the run succeeds, download the NexusAI-3.0-IPA artifact, unzip it, and sign the resulting IPA with your own authorized Apple signing identity (Sideloadly). The unsigned IPA is not directly installable. Do not change device-management or family restrictions.

Once installed and opened, configure the existing Puter Worker URL and enter your original local Nexus access code only inside the app.

The workflow uses a macOS 26 runner, Node 22, Expo prebuild and CocoaPods, then builds Release for iPhone. Compilation and real device installation are not verified until the workflow and signing succeed.
