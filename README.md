# J1-Intercom — client builds

Android v1.1.0 (local JPEG preview and Wi-Fi password change) and Windows Studio (COM control, JPEG preview).

The GitHub Actions workflow builds both applications from `J1-Intercom-clients-v1.1.0.zip` in the repository root. Upload that exact source archive to start the build. Download the APK and Windows EXE from the completed Actions run's Artifacts section.

This repository is for client builds only. Do not upload device passwords, signing keys, face templates, or local logs. The Android build uses a development signing key; the Windows executable is unsigned.
