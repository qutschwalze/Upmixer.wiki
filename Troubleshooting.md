## Installation Issues

### "The developer cannot be verified" Warning
macOS Gatekeeper blocks apps that aren't signed with a paid Apple ID.
*   **Fix:** Don't double-click the installer. Instead, **Right-click (Control-click)** the file and choose **Open**. Then click "Open" in the dialog box.

### Plugin not showing in Logic Pro (Audio Unit)
Logic sometimes caches plugin information.
1.  Restart Logic Pro.
2.  If it still doesn't appear, restart your Mac.
3.  Open the **Plugin Manager** in Logic (Logic Pro > Settings > Plug-in Manager) and perform a "Full Audio Unit Reset" or check if `Upmixer` is unchecked.

### Plugin not showing in Ableton/Reaper (VST3)
1.  Go to Preferences > Plug-ins.
2.  Click **"Rescan Plug-ins"**.
3.  Ensure you installed the VST3 version to the correct system folder (`/Library/Audio/Plug-Ins/VST3`).

---

## Audio Issues

### Phase Issues / Hollow Sound
*   **Cause:** Upmixing stereo to surround can sometimes cause phase cancellation if downmixed back to stereo incorrectly.
*   **Fix:** Check the "Correlation" meter in your DAW. If it's consistently in the red (-1), reduce the **Width** or **Depth** controls in the plugin.

### LFE (Subwoofer) is silent
*   **Cause:** The source material might not have enough low-end energy below the crossover point.
*   **Fix:** Try increasing the **LFE Cutoff** frequency (e.g., to 120Hz or 150Hz) or use the **LFE Gain** knob to boost the signal.

---

*Still stuck? Please [open a new Issue](../../issues/new) describing your problem, your OS version, and your DAW.*
