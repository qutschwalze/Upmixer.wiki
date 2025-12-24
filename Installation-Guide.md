## System Requirements
*   **OS:** macOS 10.15 (Catalina) or newer.
*   **Processor:** Intel or Apple Silicon (M1/M2/M3) - Universal Binary supported.
*   **DAW:** Any DAW that supports VST3 or AU (Logic Pro, Reaper, Ableton Live, Cubase, Nuendo).

---

## Method 1: Installer (Recommended)

1.  Go to the **[Releases](../../releases)** page.
2.  Download the latest `UpmixerInstaller.pkg`.
3.  **Right-click** the downloaded file and select **Open**.
    *   *Note:* Since this is an open-source project, the installer is not notarized by Apple. You will see a warning dialog. Clicking "Open" via the right-click menu bypasses this check safely.
4.  Follow the installation wizard steps.
5.  Restart your DAW.

**Where is it installed?**
*   **VST3:** `/Library/Audio/Plug-Ins/VST3/Upmixer.vst3`
*   **AU:** `/Library/Audio/Plug-Ins/Components/Upmixer.component`

---

## Method 2: Manual Installation (Zip)

1.  Download `Upmixer_Mac.zip` from Releases.
2.  Unzip the file.
3.  Manually move the plugin files to your system folders:
    *   Move `Upmixer.vst3` to `Macintosh HD/Library/Audio/Plug-Ins/VST3/`
    *   Move `Upmixer.component` to `Macintosh HD/Library/Audio/Plug-Ins/Components/`
4.  You may need to restart your Mac or log out/in for Audio Units to appear in Logic Pro.
