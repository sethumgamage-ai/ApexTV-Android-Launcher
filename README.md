# ApexTv — TCL Google TV Launcher

This archive contains a complete Android TV (Jetpack Compose for TV) project configured with your current ApexTv layout.

## Option A: Build the APK in the Cloud (No Installs Required)
1. Create a new GitHub repository and upload all extracted files from this ZIP.
2. Open the **Actions** tab on GitHub and wait ~2 minutes for **Build ApexTv APK** to finish.
3. Download **ApexTv-apk** from Artifacts and unzip `app-debug.apk`.

## Option B: Build Locally in Android Studio
1. Open this folder in **Android Studio** (Koala or newer).
2. Wait for Gradle Sync to finish.
3. Click **Build → Build Bundle(s) / APK(s) → Build APK(s)**.

## Install on Your TCL Google TV
1. On the TV: **Settings → System → About → tap "Android TV OS build" 7 times**.
2. Go to **Developer options** and enable **Wireless debugging** (note your TV IP).
3. Run `bash scripts/install-on-tcl.sh` (after updating `TV_IP` and `APK_PATH`).