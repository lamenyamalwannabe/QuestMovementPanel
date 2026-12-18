# Quest Movement Panel — APK build starter

This project includes a GitHub Actions workflow that builds a debug APK in the cloud.

## Build it from an iPhone
1. Sign in to GitHub and create a **new empty repository**.
2. Upload the contents of this folder to the repository (including the hidden `.github` folder).
3. Open the repository's **Actions** tab.
4. Select **Build Quest Movement Panel APK** and run the workflow, or wait for the first push build.
5. Open the completed workflow run and download the artifact named `QuestMovementPanel-debug-apk`.
6. Unzip the artifact to get `app-debug.apk`.

## Current app behavior
- Shows the exact tutorial command `setprop debug.oculus.headlock 3`.
- The Head Lock 3 button copies the command; it does not execute it.
- Includes the Pull Mod shell script transcribed from your screenshot, with a button to copy the complete script.
- The Pull Mod script ends by resetting translation Z and headlock to `0`; the app preserves that exact sequence.
- The Pull Mod button copies only; it does not execute the script.
- The app labels this as **Head Lock 3**, not as a verified Long Arms command.

## Important limitations
- This is not yet the wireless ADB command-execution version.
- Building an APK does not make the command work. A Quest wireless-debugging connection must be paired and authorized, and both commands' behavior must be tested on the headset. The screenshot does not establish that the Pull Mod works in every game.
- The APK produced by this workflow is a debug build, not a Play Store release.
