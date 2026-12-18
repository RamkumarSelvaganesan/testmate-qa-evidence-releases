# Testmate QA Evidence: downloads

Step-by-step evidence for manual testing on **macOS and Windows**. Load your test cases (Excel, CSV or text) or start a Quick run, press a hotkey to capture each step, mark Pass, Fail, Blocked or Skip, and export a Word and PDF evidence report with the original screenshots.

This repository holds the **installers only**. It is free to use (see [TERMS.md](TERMS.md)).

## Download

**[⬇ Latest release](../../releases/latest)**

| Your computer | File to download |
| --- | --- |
| Mac (Apple Silicon or Intel), macOS 13 or later | `Testmate.QA.Evidence_<version>_universal.dmg` |
| Windows 10 (1903+) or 11, no admin rights needed | `Testmate.QA.Evidence_<version>_x64-setup.exe` |
| Windows, for IT teams deploying with a tool | `Testmate.QA.Evidence_<version>_x64_en-US.msi` |

Each release lists the SHA-256 checksum of every file in `SHA256SUMS.txt`.

## Install on a Mac

1. Open the `.dmg` and drag **Testmate QA Evidence** to **Applications**.
2. Open the app. Beta builds are not yet notarized by Apple, so macOS says it cannot check the app for malware. Click **Done**, then open **System Settings → Privacy & Security**, scroll down and click **Open Anyway** next to Testmate QA Evidence. You do this once.
3. On first launch the app runs a short pre-check. Click **Open Settings** next to Screen Recording, turn on **Testmate QA Evidence**, then click **Restart** in the app.
4. When it says **You're all set**, click **Let's go**.

On a company-managed Mac, IT can pre-approve Screen Recording. Ask them for a PPPC profile for the bundle ID `io.github.testmate.qaevidence`.

## Install on Windows

1. Run `…_x64-setup.exe`. It installs for your user only and needs no admin rights.
2. Beta builds are not yet code-signed, so Windows may show **"Windows protected your PC"**. Click **More info → Run anyway**.
3. The app checks for the Microsoft Edge WebView2 Runtime (built into Windows 11) and installs it silently if it is missing.

## Uninstall

- **Mac:** drag the app from Applications to the Bin. Settings are in `~/Library/Application Support/io.github.testmate.qaevidence`.
- **Windows:** Settings → Apps → Installed apps → Testmate QA Evidence → Uninstall.

Your evidence stays in `Testmate QA Evidence Results` in your home folder until you delete it.

## Privacy

Everything stays on your computer. There is no account, no telemetry and no analytics. The app makes network calls only when you use a feature that needs one (for example a Jira upload, once that feature ships).

## Help and feedback

[Open an issue](../../issues/new/choose) to report a bug or suggest an idea. Please never attach screenshots that contain customer or personal data.
